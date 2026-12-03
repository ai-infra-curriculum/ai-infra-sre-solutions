# Exercise 05 — Cache and Retrieval Chaos Experiments — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-05-cache-and-retrieval-poisoning-chaos-experiments.md`.

## 1. Solution overview

The exercise asks the learner to simulate failures and corruption against the two "shared-state" AI surfaces that most frequently cause wrong answers rather than failed requests: the **prompt/response cache** (usually Redis-shaped) and the **retrieval surface** (usually a vector store feeding a RAG chain). Both have two failure families:

- **Availability** — cache or vector store down, slow, partitioned.
- **Integrity** — cache returns correct-looking-but-wrong entries; vector store returns stale or adversarially-poisoned chunks.

Integrity faults are the AI-specific, OWASP-ML-adjacent half. The reference solution uses:

- **Chaos Mesh `NetworkChaos`** for availability faults against the cache and the vector store.
- A **content-rewriting sidecar** (similar in shape to exercise 04's provider proxy) to inject integrity faults: TTL spoofing, poisoned cache keys, swapped embeddings, stale snapshot replay.
- Prometheus + the hourly groundedness-judge pipeline for the steady-state signals.

The design invariant: **cache and retrieval integrity faults are quality incidents, not latency incidents.** A chaos experiment that only watches p95 latency on these surfaces will miss what matters.

> Frameworks referenced: OWASP ML Top 10 (ML02 Data Poisoning covers the retrieval-surface class when the vector store is treated as part of the training/data surface; ML03 Model Output Manipulation covers what the user ultimately sees); MITRE ATLAS techniques related to data poisoning and model evasion; NIST AI RMF MEASURE 2.4 (ongoing monitoring of trustworthiness, including drift and integrity), MEASURE 2.6 (dependency monitoring), MANAGE 4.1.

## 2. Worked implementation

### 2.1 Target topology

```text
chatcat-gateway -> chatcat-cache-sidecar -> redis.chatcat.svc
                -> chatcat-rag-worker -> chatcat-vector-proxy -> qdrant.chatcat.svc
                                                              -> embedding-service
```

Both the cache and the vector store are reached via in-cluster proxies that can inject integrity faults without touching the real stores themselves. As with exercise 04, running chaos against a hosted managed cache / vector store directly is **not** acceptable.

### 2.2 Experiment A — cache unavailable (NetworkChaos partition)

Hypothesis: if Redis is unreachable for 2 minutes, the fleet serves 100% cache-miss and TTFT rises but 5xx stays below 2% and groundedness stays above 90%. Cost rises proportional to miss-rate (that's the whole point of a cache, and it should be *visible*).

```yaml
# exp-cache-partition.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: exp-cache-partition
  namespace: chaos-mesh
spec:
  action: partition
  mode: all
  duration: "2m"
  direction: both
  selector:
    namespaces: [chatcat]
    labelSelectors: { app: chatcat-cache-sidecar, chaos-ok: "true" }
  target:
    selector:
      namespaces: [chatcat]
      labelSelectors: { app: redis, chaos-ok: "true" }
    mode: all
```

Observations to expect:

- Cache hit rate (`chatcat_cache_hits_total / chatcat_cache_requests_total`) → 0.
- TTFT p95 roughly doubles (every request now goes through the full model path).
- 5xx **must not** rise. If it does, your cache client is failing requests on cache-miss instead of degrading to compute-fresh.
- Cost / provider-token rate rises proportional to miss-rate. This is correct behavior, not a bug.

### 2.3 Experiment B — slow cache (NetworkChaos delay)

Hypothesis: 500 ms added latency on Redis calls either times out at the cache client (in which case the fleet degrades to miss and behaves like Experiment A) or hangs synchronously on the hot path (in which case TTFT catastrophically regresses). Either outcome is informative; a client with no timeout on cache calls is a hidden incident waiting to happen.

```yaml
# exp-cache-slow.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: exp-cache-slow
  namespace: chaos-mesh
spec:
  action: delay
  mode: all
  duration: "3m"
  direction: both
  selector:
    namespaces: [chatcat]
    labelSelectors: { app: chatcat-cache-sidecar, chaos-ok: "true" }
  target:
    selector:
      namespaces: [chatcat]
      labelSelectors: { app: redis, chaos-ok: "true" }
    mode: all
  delay:
    latency: "500ms"
    jitter: "100ms"
```

### 2.4 Experiment C — cache integrity (TTL spoofing + stale body)

The cache sidecar reads a `CHAOS_CACHE_MODE` env var. Available modes:

- `ttl-spoof` — accept a `SET key value EX 60` but silently keep the value until `GET` for one hour. Simulates a cache that forgets to expire entries after a model release.
- `stale-swap` — on `GET`, return a response body saved three releases ago. Simulates stale entries surviving a corrupted invalidation bus.
- `prompt-flip` — return a cache hit from *different* prompt's key with ~10% probability. Simulates a hashing / key-collision bug.
- `random-null` — 5% of `GET` return `(nil)`. Simulates ambient corruption. Equivalent in observable effect to a miss, but flapping between modes.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: chatcat-cache-sidecar-chaos
  namespace: chatcat
data:
  CHAOS_CACHE_MODE: "stale-swap"
  CHAOS_CACHE_RATE: "0.25"
---
apiVersion: batch/v1
kind: Job
metadata:
  name: chaos-apply-cache-stale-swap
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
              kubectl set env deploy/chatcat-cache-sidecar \
                CHAOS_CACHE_MODE=stale-swap CHAOS_CACHE_RATE=0.25
              sleep 300
              kubectl set env deploy/chatcat-cache-sidecar \
                CHAOS_CACHE_MODE- CHAOS_CACHE_RATE-
```

The sidecar must emit `chatcat_cache_chaos_applied_total{mode=…}` so Prometheus can confirm the chaos landed, and must still obey the circuit-breaker pattern (no infinite loops on its own fault path).

### 2.5 Experiment D — retrieval unavailable (vector-store partition)

Hypothesis: with the vector store unreachable, the RAG chain either (a) degrades to the model's parametric knowledge with a visible "retrieval degraded" marker, or (b) fails requests cleanly with a 503. Silent fallback to parametric is the case the experiment is designed to catch; it is almost always wrong.

```yaml
# exp-vector-partition.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: exp-vector-partition
  namespace: chaos-mesh
spec:
  action: partition
  mode: all
  duration: "2m"
  direction: both
  selector:
    namespaces: [chatcat]
    labelSelectors: { app: chatcat-vector-proxy, chaos-ok: "true" }
  target:
    selector:
      namespaces: [chatcat]
      labelSelectors: { app: qdrant, chaos-ok: "true" }
    mode: all
```

### 2.6 Experiment E — retrieval integrity (stale snapshot + poisoned chunk)

`chatcat-vector-proxy` reads `CHAOS_VECTOR_MODE`:

- `stale-snapshot` — forward queries to a read-only snapshot of the vector store from 30 days ago. Simulates failed replication or a rollback that left retrieval frozen while content changed.
- `low-relevance-noise` — inject one high-rank chunk per query from a known-low-relevance "noise" collection. Does not poison with adversarial content — this is a *drift / integrity* test, not a Red Team exercise.
- `truncated-k` — return `top_k / 2` chunks instead of `top_k`. Simulates partial index corruption.

The explicit non-goal: **this experiment does not inject malicious / adversarial retrieval content.** That is a separate security exercise with a separate approval process. Simulating stale and reduced-quality retrieval is the chaos-engineering variant; adversarial poisoning is a red-team / security review, both referenced in OWASP ML02 and MITRE ATLAS but handled under a different governance process. Mixing them is how a chaos program turns into a self-inflicted security incident.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: chatcat-vector-proxy-chaos
  namespace: chatcat
data:
  CHAOS_VECTOR_MODE: "stale-snapshot"
  CHAOS_VECTOR_RATE: "1.0"
  CHAOS_SNAPSHOT_ID: "snapshot-2026-11-02"
```

Rollback: unset the env vars; the proxy returns to pass-through.

### 2.7 Steady-state signals

```promql
# Cache hit rate — primary cache steady-state.
sum(rate(chatcat_cache_hits_total[1m]))
  / sum(rate(chatcat_cache_requests_total[1m]))

# 5xx at the gateway attributable to cache/vector dependencies.
sum(rate(chatcat_gateway_requests_total{status=~"5..",upstream=~"cache|vector"}[1m]))
  / sum(rate(chatcat_gateway_requests_total[1m]))

# Retrieval: top-k returned per query. Should drop to 0 under partition (then handled)
# and should NOT silently drop by half (that is the Experiment E truncated-k signature).
histogram_quantile(0.5, sum by (le) (rate(chatcat_retrieval_results_count_bucket[5m])))

# Retrieval: freshness. Oldest chunk age among top-k. Spikes on stale-snapshot.
max(chatcat_retrieval_chunk_age_seconds_bucket)

# Quality: groundedness. The primary signal that integrity chaos is doing harm.
chatcat_eval_groundedness_pass_rate

# Quality: answer-citation agreement. Secondary signal for RAG integrity.
chatcat_eval_citation_support_rate

# Cost: provider-token rate. Should rise ~1/hit-rate on cache outage.
sum(rate(chatcat_provider_tokens_total[1m]))

# Chaos-applied: proof the injection landed.
sum by (mode) (rate(chatcat_cache_chaos_applied_total[1m]))
sum by (mode) (rate(chatcat_vector_chaos_applied_total[1m]))
```

> Note: `chatcat_retrieval_chunk_age_seconds` requires every indexed chunk to carry an indexed-at timestamp in the vector store's payload and the proxy to surface it as a Prometheus bucket. If your vector proxy doesn't emit this today, add it before running Experiment E; otherwise stale-snapshot is invisible.

### 2.8 Abort conditions

| Signal                               | Abort threshold                               |
|--------------------------------------|-----------------------------------------------|
| 5xx rate (cache/vector upstream)     | > 2% for 1 min                                |
| Groundedness pass rate               | < 80% for 10 min                              |
| Answer-citation agreement            | < 75% for 10 min                              |
| TTFT p95                             | > 5x 7-day baseline for 2 min                 |
| Cost burn                            | > 10x baseline for 5 min                      |
| Chaos-applied counter                | == 0 for > 60 s while experiment is "active"  |

The last row — abort because chaos is **not** happening despite the manifest being applied — is specific to integrity faults. Silent no-op is the worst outcome: you record "experiment passed" when nothing actually ran. StatusCheck must assert that `rate(chatcat_cache_chaos_applied_total[1m]) > 0` during the chaos window.

### 2.9 Framework mapping

- **OWASP ML Top 10 ML02 Data Poisoning** — the stale-snapshot and low-relevance-noise experiments rehearse the detection surface for a poisoned retrieval index, without actually injecting adversarial content. The detection pipeline is what gets tested.
- **OWASP ML Top 10 ML03 Model Output Manipulation** — cache integrity faults can look to the user like output manipulation; the experiments test whether the fleet surfaces the condition (telemetry, groundedness drop) vs. silently serving wrong answers.
- **MITRE ATLAS** techniques for data poisoning / model evasion present as retrieval or output integrity faults on the receiving side; these experiments validate the sensors.
- **NIST AI RMF MEASURE 2.4** — ongoing monitoring of trustworthiness including integrity.
- **NIST AI RMF MEASURE 2.6** — dependency monitoring (cache, vector store).
- **NIST AI RMF MANAGE 4.1** — post-deployment monitoring processes.

## 3. Validation steps

1. **Baseline.** 30-minute no-chaos window under realistic load with a representative canary prompt set. Record all steady-state signals including cache hit rate, groundedness, citation-support, and retrieval freshness.
2. **Experiment A (cache partition).** Apply; observe hit rate → 0, TTFT p95 roughly doubles, 5xx flat, cost rises ~1/hit-rate. If 5xx rises, the cache client is wrong; stop and fix.
3. **Experiment B (cache slow).** Apply; observe whether the cache client times out (converges to Experiment A behavior) or hangs (TTFT catastrophically regresses). Record which, and whether that matches the intended design.
4. **Experiment C (cache integrity).** Apply `stale-swap`. Groundedness drops; `chatcat_cache_chaos_applied_total{mode="stale-swap"}` is non-zero. Repeat with `prompt-flip` and `ttl-spoof`.
5. **Experiment D (vector partition).** Apply; observe whether the RAG chain degrades with a visible marker (correct) or silently falls back to parametric answers (bug).
6. **Experiment E (retrieval integrity).** Apply `stale-snapshot`. `chatcat_retrieval_chunk_age_seconds` spikes; groundedness drops; citation-support drops. Repeat with `low-relevance-noise` and `truncated-k`.
7. **Abort-on-silent-no-op drill.** Apply an experiment but misconfigure the sidecar so `CHAOS_CACHE_MODE=noop`. Confirm the `chaos-applied counter == 0` abort fires.
8. **Cleanup.** Unset all `CHAOS_*` env vars, delete all NetworkChaos / Schedule / Job resources, verify `chatcat_*_chaos_applied_total` counters are flat.
9. **Report diff.** Cross-reference the cache and retrieval integrity experiments against the week's drift-monitoring dashboard (from mod-104 exercise-05): the same signals should be the first-line detection in production.

## 4. Rubric

| Criterion                                                                           | Pass bar | Weight |
|-------------------------------------------------------------------------------------|---------|--------|
| Chaos targets in-cluster proxies / sidecars, not real managed stores                 | yes/no  | 3      |
| Both availability AND integrity faults covered for cache and for retrieval           | yes/no  | 3      |
| Steady-state includes cache hit rate, groundedness, retrieval freshness              | yes/no  | 3      |
| "Chaos-applied counter == 0" abort configured (silent-no-op guard)                   | yes/no  | 2      |
| Integrity experiment excludes adversarial content; non-goal stated explicitly        | yes/no  | 2      |
| Hypothesis distinguishes "degrade with marker" from "silently serve wrong"           | yes/no  | 2      |
| Framework mapping covers OWASP ML02 + ML03 + MITRE ATLAS references                  | yes/no  | 1      |
| Cost signal observed during cache unavailability                                     | yes/no  | 1      |
| Cleanup unsets all `CHAOS_*` env vars                                                | yes/no  | 1      |
| Retrieval chunk-age signal is available (or added as prerequisite)                   | yes/no  | 2      |

Pass bar: >= 15 / 20 and no 0 on any weighted-2-or-more category.

## 5. Common mistakes

- **Running integrity chaos against the real cache / vector store.** Poisoning real data in a shared store, even temporarily, has made real teams unable to roll back cleanly. Always use the proxy/sidecar pattern.
- **Mixing chaos integrity tests with adversarial red-team content.** This exercise is for detection-pipeline testing, not security review. Red-team content needs separate approvals and separate rollback plans.
- **No freshness signal on retrieval.** Stale-snapshot chaos is invisible without `chatcat_retrieval_chunk_age_seconds`. Add the metric before running Experiment E.
- **No groundedness signal.** All integrity chaos relies on groundedness / citation-support as the "did this cause harm?" signal. Without them, you're running expensive placebo.
- **Silent no-op.** The sidecar "runs the chaos" but a bug in the mode parsing means it falls through to pass-through. Chaos counter stays at 0; experiment reports green. Guard with the abort rule above.
- **Treating cache unavailability as an incident.** It is a degradation, not an outage. If 5xx rises on cache down, the cache is on the hot path and the system has a latent bug — that is the finding.
- **Clearing the cache as the "test."** `FLUSHALL` is not chaos; it's a cold start. Chaos means persistent, partial, time-boxed failure. A cold-start test is useful, but it is a *separate* exercise.
- **Running vector-store chaos while the indexer is live.** Partitioning Qdrant while a re-indexing job is in flight can corrupt replicas for real. Pause the indexer for the duration of availability experiments.
- **No acknowledgment in the UI.** When the RAG chain degrades to parametric answers, the user must see a "retrieval degraded" marker, or the chaos pipeline becomes a user-trust pipeline. The experiment should verify the marker is present when the chain is in degraded mode.
- **Cost blindness.** Cache partition 10x's provider spend. Cost abort at 10x baseline is a hard cap.

## 6. References

- Chaos Mesh NetworkChaos — https://chaos-mesh.org/docs/simulate-network-chaos-on-kubernetes/
- Chaos Mesh Workflow — https://chaos-mesh.org/docs/create-chaos-mesh-workflow/
- Redis cache failure patterns (invalidation / staleness) — https://redis.io/docs/latest/develop/use/patterns/
- Qdrant snapshots & backups — https://qdrant.tech/documentation/concepts/snapshots/
- Principles of Chaos Engineering — https://principlesofchaos.org/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook — https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook
