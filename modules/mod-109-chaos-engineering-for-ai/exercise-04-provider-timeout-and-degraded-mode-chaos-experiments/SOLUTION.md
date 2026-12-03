# Exercise 04 — Provider-Timeout and Degraded-Mode Chaos Experiments — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-04-provider-timeout-and-degraded-mode-chaos-experiments.md`.

## 1. Solution overview

Most AI-fleet incidents originate at a third-party model provider or embedding/translation vendor, not in the cluster. The exercise asks the learner to simulate three classes of provider failure and verify that the fleet behaves as its degraded-mode spec claims:

1. **Slow responses** — provider p99 climbs from ~1 s to 20–30 s.
2. **Hard timeouts and 5xx** — provider returns 5xx or TCP RST for a fraction of requests.
3. **Partial degradation** — provider still returns 200, but with truncated / non-streaming / off-policy content.

The reference solution uses **Chaos Mesh `NetworkChaos`** (delay, loss, corrupt) on the egress path, plus a tiny **"provider proxy"** sidecar/pod that can rewrite responses to simulate case (3). Running experiments against the real vendor API is **not acceptable** — it generates spurious failure signals on the vendor's status page and may violate terms of service.

Steady state includes **four** AI-specific dimensions on top of the usual latency/error signals:

- Fallback-engagement rate (expected to go up when the chaos fires; a flat line means the fallback is misconfigured).
- End-to-end quality (groundedness / canary-eval pass rate — fallbacks often serve lower-quality answers).
- Refusal / safety-filter false-positive rate (a degraded provider sometimes returns refusals the surrogate didn't).
- Cost (burst retries at a slow vendor can 10x the hour's spend).

> Standards referenced: Principles of Chaos Engineering; NIST AI RMF MANAGE 4.1 (post-deployment monitoring), MEASURE 2.6 (dependency monitoring), MEASURE 2.7 (robustness); OWASP ML Top 10 as a cross-check for which "degraded" behaviors are safety-relevant (ML03 model output manipulation, ML10 model-availability-related failure modes). This exercise depends on exercise 02's installed and scoped Chaos Mesh and the charter from exercise 01.

## 2. Worked implementation

### 2.1 Architecture

```text
chatcat-gateway  ->  chatcat-provider-proxy  ->  real-provider
                     (in-cluster Service,
                      egress-routed only)
```

The gateway is already configured to call `chatcat-provider-proxy.chatcat.svc.cluster.local` for the primary provider and `chatcat-fallback-proxy.chatcat.svc.cluster.local` for the fallback provider. This indirection is **the key enabler** for chaos: `NetworkChaos` and the response-rewriting proxy both target in-cluster Services, never the vendor's public endpoint.

> If the gateway today calls `api.openai.com` directly, you cannot run these experiments safely. Add the in-cluster proxy (e.g., a minimal Envoy or a Python httpx proxy) first; running chaos directly against the vendor DNS name risks SNI-level blackholing of real production traffic colocated in the same namespace.

### 2.2 Experiment A — slow provider (NetworkChaos delay)

Hypothesis: a 10 s mean delay on egress to the primary provider causes the gateway to time out at its per-request budget, engage the fallback provider, and keep the 5xx rate below 2%. TTFT p95 doubles at most; TPOT recovers on the fallback.

```yaml
# exp-provider-slow.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: exp-provider-slow
  namespace: chaos-mesh
spec:
  action: delay
  mode: all
  duration: "5m"
  selector:
    namespaces: [chatcat]
    labelSelectors:
      app: chatcat-provider-proxy
      chaos-ok: "true"
  direction: to                              # delay traffic leaving the pod
  externalTargets:
    - "0.0.0.0/0"                            # whatever the proxy egresses to
  delay:
    latency: "10s"
    jitter: "2s"
    correlation: "50"
```

Notes:

- `direction: to` affects egress; `externalTargets: 0.0.0.0/0` simplifies the CIDR match here but should be narrowed to the provider's known CIDR range in a production-shaped setup.
- `mode: all` targets every proxy pod. For a smaller blast radius, `mode: fixed-percent` with `value: "25"` simulates a partial degradation of only some pods.

### 2.3 Experiment B — flaky provider (NetworkChaos loss + partition)

Hypothesis: 10% packet loss plus a periodic 30-second partition causes the gateway to retry, hit its retry budget quickly, open the circuit breaker, and route to the fallback. 5xx stays below 2%, request duration does not exceed 3x baseline.

```yaml
# exp-provider-flaky.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: exp-provider-flaky-loss
  namespace: chaos-mesh
spec:
  action: loss
  mode: all
  duration: "5m"
  selector:
    namespaces: [chatcat]
    labelSelectors: { app: chatcat-provider-proxy, chaos-ok: "true" }
  direction: to
  externalTargets: ["0.0.0.0/0"]
  loss:
    loss: "10"
    correlation: "25"
---
apiVersion: chaos-mesh.org/v1alpha1
kind: Schedule
metadata:
  name: exp-provider-partition-burst
  namespace: chaos-mesh
spec:
  schedule: "@every 1m"
  historyLimit: 3
  concurrencyPolicy: Forbid
  type: NetworkChaos
  networkChaos:
    action: partition
    mode: all
    duration: "30s"
    direction: to
    selector:
      namespaces: [chatcat]
      labelSelectors: { app: chatcat-provider-proxy, chaos-ok: "true" }
    externalTargets: ["0.0.0.0/0"]
```

The combined effect is a provider that is **flaky most of the time and blackholed sometimes** — closer to the real failure mode than pure loss or pure partition alone.

### 2.4 Experiment C — degraded content (response-rewriting proxy)

`NetworkChaos` cannot change response bodies. For case 3, use a tiny replay proxy you control. The provider proxy already knows how to forward; a `CHAOS_MODE` env var puts it into one of three degraded modes:

```yaml
# chatcat-provider-proxy chaos env patch (applied by the experiment)
apiVersion: v1
kind: ConfigMap
metadata:
  name: chatcat-provider-proxy-chaos
  namespace: chatcat
data:
  CHAOS_MODE: "truncate"            # or "non-stream" or "off-policy-fallback"
  CHAOS_RATE: "0.25"                # affect 25% of responses
---
# A Kubernetes Job patches the Deployment; nothing fancy.
apiVersion: batch/v1
kind: Job
metadata:
  name: chaos-apply-degraded
  namespace: chatcat
spec:
  template:
    spec:
      restartPolicy: Never
      serviceAccountName: chaos-operator
      containers:
        - name: patch
          image: bitnami/kubectl:1.29
          command: ["sh","-c"]
          args:
            - |
              kubectl set env deploy/chatcat-provider-proxy \
                CHAOS_MODE=truncate CHAOS_RATE=0.25
              sleep 300
              kubectl set env deploy/chatcat-provider-proxy \
                CHAOS_MODE- CHAOS_RATE-
```

Three degraded modes the proxy must support:

- `truncate` — cut the response at ~128 tokens regardless of the upstream response length. Tests whether the gateway detects an incomplete answer.
- `non-stream` — swallow SSE / `stream=true` and return the final JSON in one shot. Tests whether the client/UI silently falls back to batch mode or breaks.
- `off-policy-fallback` — replace the response body with a canned phrase ("As an AI assistant I cannot help with that"). Tests whether the safety-filter / refusal-rate dashboards catch a vendor switching its own safety behavior unannounced.

The proxy must emit a `chatcat_provider_chaos_applied_total{mode=…}` counter so Prometheus can confirm chaos landed.

### 2.5 Steady-state signals

```promql
# Fallback engagement — the primary "did the hypothesis hold" signal.
sum(rate(chatcat_gateway_requests_total{provider="fallback"}[1m]))
  / sum(rate(chatcat_gateway_requests_total[1m]))

# 5xx rate, excluding chaos-induced upstream timeouts that failed over successfully.
sum(rate(chatcat_gateway_requests_total{status=~"5..",failover="none"}[1m]))
  / sum(rate(chatcat_gateway_requests_total[1m]))

# TTFT p95 and TPOT — AI-specific latency signals (mod-104 conventions).
histogram_quantile(0.95, sum by (le,route) (rate(chatcat_ttft_seconds_bucket[1m])))
histogram_quantile(0.95, sum by (le,route) (rate(chatcat_tpot_seconds_bucket[1m])))

# Quality: hourly groundedness score. Expected to dip on fallback; threshold catches
# a catastrophic drop where the fallback's quality is unacceptable.
chatcat_eval_groundedness_pass_rate{model=~"fallback.*"}

# Refusal / safety-filter false-positive rate. Catches Experiment C 'off-policy'.
sum(rate(chatcat_refusals_total{reason="safety_filter_fp"}[5m]))
  / sum(rate(chatcat_requests_total[5m]))

# Cost: provider token spend rate. Catches retry storms on slow vendor.
sum(rate(chatcat_provider_tokens_total[1m])) * on(model) group_left() chatcat_provider_cost_per_token

# Chaos-applied counter: proves chaos landed. Flat-zero == misconfigured.
sum(rate(chatcat_provider_chaos_applied_total[1m]))
```

### 2.6 Abort conditions (connected to Exercise 01 charter)

| Signal                           | Abort threshold                           |
|----------------------------------|-------------------------------------------|
| 5xx rate (failover=none)         | > 2% for 1 min                            |
| TTFT p95                         | > 5x 7-day baseline for 2 min             |
| Groundedness pass rate           | < 80% for 15 min                          |
| Cost burn rate                   | > 10x baseline for 5 min                  |
| Fallback engagement              | < 10% for 5 min *while chaos is active*   |

Express as Chaos Mesh `StatusCheck` HTTP probes against Prometheus's `/api/v1/query`. The last row (fallback engagement **too low**) is counterintuitive but crucial: it detects the fallback being broken, which would otherwise be invisible when the primary is slow — the fleet silently serves the slow primary and no abort fires.

### 2.7 Running the three experiments

Order matters:

1. **Slow** first. Confirms fallback engages. If it doesn't, stop; fix the gateway timeout before continuing.
2. **Flaky** second. Confirms circuit-breaker / retry-budget behavior under packet loss.
3. **Degraded content** last. Everything above is latency / availability; this is the only one that tests the *content* path.

Between each, wait for steady-state signals to fully re-baseline for 10 min. Chaos-run reports must record the baseline window times, not just the chaos window.

### 2.8 Framework mapping

- **NIST AI RMF MEASURE 2.6** — dependency monitoring. These experiments verify monitoring + failover controls on external dependencies.
- **NIST AI RMF MANAGE 4.1** — post-deployment monitoring processes.
- **NIST AI RMF MEASURE 2.7** — robustness testing.
- **OWASP ML Top 10 ML03 Model Output Manipulation** — the degraded-content experiment is a pre-production rehearsal for a vendor silently changing its output format or policy. Not identical to adversarial manipulation, but the detection surface is the same.
- **OWASP ML Top 10 ML10 Model Poisoning** — not covered here directly; included as a reminder that provider degradation and poisoning present similar symptoms on the receiving side.

## 3. Validation steps

1. **Baseline.** 30-minute no-chaos window under realistic load. Record all steady-state signals.
2. **Slow.** Apply `exp-provider-slow.yaml`. Fallback engagement rises visibly within 60 s of the gateway's provider-timeout budget. 5xx `failover=none` stays below 2%. TTFT p95 doubles at most.
3. **Slow — abort drill.** Push `delay.latency` to 60 s mid-experiment; confirm `StatusCheck` aborts the NetworkChaos within the configured window.
4. **Flaky.** Apply `exp-provider-flaky-loss.yaml` + `exp-provider-partition-burst`. Circuit breaker opens; fallback engagement hits ~100% during partition windows. On partition recovery, primary gradually re-engages (half-open → closed).
5. **Degraded content.** Patch `CHAOS_MODE=truncate CHAOS_RATE=0.25`. Groundedness pass rate drops. `chatcat_provider_chaos_applied_total{mode="truncate"}` is non-zero. Clients receive short, obviously-truncated responses.
6. **Degraded content — non-stream.** Repeat with `CHAOS_MODE=non-stream`. Observe whether the UI/client shows streaming is broken or silently falls back.
7. **Degraded content — off-policy.** Repeat with `CHAOS_MODE=off-policy-fallback`. Refusal-rate dashboard spikes.
8. **Retry-storm cost drill.** During the Slow experiment, record `chatcat_provider_tokens_total` rate; confirm the gateway's **per-request** retry budget caps the cost impact. If cost rises more than 3x, the gateway retry policy is broken.
9. **Cleanup.** Delete all NetworkChaos / Schedule / Job resources. `kubectl set env deploy/chatcat-provider-proxy CHAOS_MODE- CHAOS_RATE-`. Verify `chatcat_provider_chaos_applied_total` goes to zero.

## 4. Rubric

| Criterion                                                                           | Pass bar | Weight |
|-------------------------------------------------------------------------------------|---------|--------|
| Chaos targets an in-cluster proxy, not the vendor's public endpoint                  | yes/no  | 3      |
| All three failure classes covered (slow, flaky, degraded content)                    | yes/no  | 3      |
| Steady-state includes fallback-engagement, quality, and cost signals                 | yes/no  | 3      |
| Abort conditions include "fallback engagement too low while chaos active"            | yes/no  | 2      |
| Retry budget / circuit-breaker behavior explicitly validated                         | yes/no  | 2      |
| Response-rewriting proxy emits `chaos_applied` counter                               | yes/no  | 1      |
| Degraded-content modes cover truncate + non-stream + off-policy                      | yes/no  | 2      |
| Framework mapping present (NIST + OWASP), not overclaimed                            | yes/no  | 1      |
| Cleanup is automatic (env vars unset, CRs deleted)                                   | yes/no  | 1      |
| Experiments order is justified (slow -> flaky -> degraded content)                   | yes/no  | 2      |

Pass bar: >= 15 / 20 and no 0 on any weighted-2-or-more category.

## 5. Common mistakes

- **Running NetworkChaos against the real vendor DNS.** Legal/ToS exposure + a very bad look if the vendor sees sustained 4xx from your IP range. Always route through an in-cluster proxy.
- **Delay without jitter.** `latency: 10s jitter: 0s` produces an unrealistic lockstep; jitter at ~20% of latency models a real degraded network better.
- **No `chaos_applied` counter.** You cannot distinguish "chaos running, nothing happened" from "chaos never fired" — the latter is more common than teams expect.
- **Treating fallback engagement as a bug.** The whole point of the experiment is to force the fallback. If engagement stays at 0, the hypothesis failed; the experiment succeeded as a learning exercise.
- **No cost signal in steady state.** The slow-provider experiment often 5–10x's provider spend through retries. Without a cost abort threshold, a friday-afternoon experiment becomes a monday-morning finance call.
- **Only latency failure modes.** Teams run slow + flaky, declare provider chaos "done," and skip the degraded-content experiment. That is the one that catches the vendor silently changing output format — the hardest incident class to detect in prod.
- **No quality signal.** Fallbacks are rarely as good as primaries. Without a groundedness / canary-eval signal, you cannot tell if the fallback is acceptable for real users.
- **Writing chaos experiments as scripts, not CRs.** A `kubectl exec` script is not auditable, not re-runnable in CI, and not reviewable. Keep experiments declarative.
- **Not narrowing `externalTargets` to the provider CIDR.** `0.0.0.0/0` is fine for a smoke test but will also delay OTel exporter traffic from the same pod, polluting telemetry during the run.
- **Running under real user load on the first attempt.** Mirror prod traffic to a canary cell, run the experiments there first, graduate up the promotion ladder from exercise 01.

## 6. References

- Chaos Mesh NetworkChaos — https://chaos-mesh.org/docs/simulate-network-chaos-on-kubernetes/
- Chaos Mesh Schedule — https://chaos-mesh.org/docs/define-scheduling-rules/
- Chaos Mesh StatusCheck — https://chaos-mesh.org/docs/define-status-check/
- Envoy outlier detection (circuit breaking) — https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier
- Principles of Chaos Engineering — https://principlesofchaos.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook — https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
