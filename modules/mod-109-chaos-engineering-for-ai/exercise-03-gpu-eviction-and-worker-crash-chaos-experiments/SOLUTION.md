# Exercise 03 — GPU Eviction and Worker-Crash Chaos Experiments — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-03-gpu-eviction-and-worker-crash-chaos-experiments.md`.

## 1. Solution overview

The exercise asks the learner to design and run two related chaos experiments against a GPU-backed inference fleet: **GPU-node eviction** (the serving pod loses its underlying node) and **in-flight worker crash** (the serving process dies mid-request). Both are real failures on spot/preemptible GPU capacity; the question is whether the fleet handles them gracefully (fast failover, no silent dropped requests, no stuck leases) or quietly loses requests.

The reference solution has four parts:

1. A target serving topology (two inference workers behind a Service, each with one GPU).
2. Two Chaos Mesh manifests — one `NodeChaos`/host-level eviction simulation, one `PodChaos` kill-signal against the in-flight worker.
3. The specific signals and thresholds that make each experiment pass or fail — including the AI-specific ones (in-flight token stream break, TTFT regression on retry).
4. The abort conditions tied to the steady-state hypothesis authored in exercise 01.

Assumed stack: a serving framework that exposes OTel semantic conventions for GenAI (`gen_ai.request.model`, `gen_ai.response.*`) plus `nvidia_gpu_*` DCGM metrics. This mirrors the stack used in mod-104.

> This exercise depends on exercise 02 (installed and scoped Chaos Mesh) and the charter from exercise 01 (steady-state hypothesis + abort conditions). Do not run it standalone on a fleet without those guardrails.

## 2. Worked implementation

### 2.1 Target topology

```yaml
# chatcat-worker.yaml — the target. Must exist before applying any experiment.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatcat-worker
  namespace: chatcat-chaos-target
  labels:
    app: chatcat-worker
    chaos-ok: "true"
spec:
  replicas: 2
  selector:
    matchLabels: { app: chatcat-worker }
  template:
    metadata:
      labels:
        app: chatcat-worker
        chaos-ok: "true"
    spec:
      terminationGracePeriodSeconds: 45     # must be > longest in-flight request budget
      containers:
        - name: worker
          image: your-registry/chatcat-worker:v1.0.0
          ports: [{ containerPort: 8080 }]
          resources:
            limits:
              nvidia.com/gpu: "1"
              memory: 24Gi
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 2
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh","-c","/app/drain.sh && sleep 10"]
```

Two notes on the template that matter for chaos behavior:

- `terminationGracePeriodSeconds: 45` lets `drain.sh` close the HTTP/2 listener, finish or deliberately abort active streams, and emit a final telemetry flush. Without a drain hook, pod-kill chaos reports as "recovery fast" while quietly dropping user requests mid-stream.
- `preStop` drain is **expected to abort in-flight generations gracefully with a signaled end-of-stream**, not to wait for them to finish. Finishing them during a chaos drill misrepresents behavior under true SIGKILL.

### 2.2 Experiment A — in-flight worker crash (PodChaos, SIGKILL)

Hypothesis: a `SIGKILL` on one worker during a sustained generation load **does not** drop in-flight requests silently; the client sees an upstream error with a trace ID, and the Service routes new requests to the surviving worker within the readiness probe window.

```yaml
# exp-worker-sigkill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: exp-worker-sigkill
  namespace: chaos-mesh
spec:
  action: pod-kill
  mode: one
  gracePeriod: 0                              # SIGKILL semantics, not SIGTERM drain
  duration: "0s"
  selector:
    namespaces: [chatcat-chaos-target]
    labelSelectors:
      app: chatcat-worker
      chaos-ok: "true"
```

Why `gracePeriod: 0`: we are specifically testing the `SIGKILL` path. A separate experiment (`exp-worker-sigterm-drain`, below) tests the graceful drain path.

```yaml
# exp-worker-sigterm-drain.yaml — companion experiment
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: exp-worker-sigterm-drain
  namespace: chaos-mesh
spec:
  action: pod-kill
  mode: one
  # Default gracePeriod honors terminationGracePeriodSeconds, exercising preStop drain.
  duration: "0s"
  selector:
    namespaces: [chatcat-chaos-target]
    labelSelectors:
      app: chatcat-worker
      chaos-ok: "true"
```

Run order: SIGTERM/drain experiment first, SIGKILL second. If drain behavior is broken, the SIGKILL result is uninterpretable — you cannot tell "we lost requests because drain is broken" from "we lost requests because routing is broken."

### 2.3 Experiment B — GPU-node eviction (spot-instance style)

Chaos Mesh cannot literally preempt a spot node, but three mechanisms approximate it well enough for the experiment:

1. **Cordon + drain** (`kubectl cordon <node> && kubectl drain <node> --ignore-daemonsets`) — a simulated eviction, same control flow as the autoscaler/node problem detector draining a condemned node.
2. **Chaos Mesh `StressChaos`** oversubscribing GPU memory to force an OOM on the node's workers — tests the "node still up, worker dead" boundary.
3. **Chaos Mesh `HostChaos`** (available in some Chaos Mesh versions) or Chaos Mesh's **Cloud-native chaos** integration against a cloud provider API to issue a real spot-interruption — closest to production, highest blast radius.

The reference solution uses path (1) for first-run safety, paired with a `PodChaos` to ensure the in-flight-kill case is also covered:

```yaml
# exp-gpu-node-eviction.yaml — orchestrated as a Workflow in Chaos Mesh
apiVersion: chaos-mesh.org/v1alpha1
kind: Workflow
metadata:
  name: exp-gpu-node-eviction
  namespace: chaos-mesh
spec:
  entry: eviction-sequence
  templates:
    - name: eviction-sequence
      templateType: Serial
      children:
        - mark-cordon
        - kill-workers-on-node
        - wait-recovery

    - name: mark-cordon
      templateType: Task
      task:
        container:
          image: bitnami/kubectl:1.29
          command: ["sh","-c"]
          args:
            - |
              NODE=$(kubectl get pods -n chatcat-chaos-target \
                     -l app=chatcat-worker -o jsonpath='{.items[0].spec.nodeName}')
              echo "Cordoning $NODE"
              kubectl cordon "$NODE"

    - name: kill-workers-on-node
      templateType: PodChaos
      podChaos:
        action: pod-kill
        mode: all                              # all worker pods on the cordoned node
        selector:
          namespaces: [chatcat-chaos-target]
          labelSelectors:
            app: chatcat-worker
            chaos-ok: "true"
          # fieldSelectors by nodeName must be set by the mark-cordon step; see note.

    - name: wait-recovery
      templateType: Suspend
      deadline: 5m
```

> Note: Chaos Mesh's PodChaos does not accept a dynamic `fieldSelector` at CR-apply time. For a production version of this workflow, use `pod-failure` with an explicit pod-name list produced by the cordon step, or script the whole eviction outside Chaos Mesh and use Chaos Mesh only for the kill. Shown here in the simplest form that reads cleanly.

A workflow is used instead of a single PodChaos because an eviction is a *sequence* (cordon → scheduler stops placing new pods → existing pods are killed → replacement lands elsewhere) and the experiment must verify each step, not just the final state.

### 2.4 Companion fault — DCGM Xid / ECC-error class (optional advanced path)

A real GPU incident class is a Xid error on the GPU itself (memory ECC, SM fault). DCGM reports this via `DCGM_FI_DEV_XID_ERRORS`. Chaos Mesh cannot generate a real Xid; the closest approximation is `StressChaos` with a GPU-stress image (`nvidia/cuda-samples` + `gpu-burn`) to drive `DCGM_FI_DEV_GPU_TEMP` and power into a throttling regime. Document this explicitly as a *mimic* in the run report, not a true Xid fault.

### 2.5 Steady-state signals

```promql
# Fleet-level: in-flight requests. Must not go to zero during a single-pod failure.
sum(chatcat_worker_in_flight_requests)

# Fleet-level: 5xx + upstream-error rate at the gateway.
sum(rate(chatcat_gateway_requests_total{status=~"5..|upstream_error"}[1m]))
  / sum(rate(chatcat_gateway_requests_total[1m]))

# Worker-level: readiness. Should recover to 2/2 within replacement budget.
sum by (deployment) (
  kube_deployment_status_replicas_available{deployment="chatcat-worker"}
)

# AI-specific: TTFT p95. Should stay <= 2x baseline through the failover.
histogram_quantile(0.95, sum by (le,route) (
  rate(chatcat_ttft_seconds_bucket[1m])
))

# AI-specific: streaming-abort rate. Count of generations that ended with
# status=aborted. Required to distinguish "clean drain-abort" from "silent drop."
sum(rate(chatcat_stream_terminations_total{reason="aborted"}[1m]))
  / sum(rate(chatcat_stream_terminations_total[1m]))

# GPU: DCGM GPU-utilization on the surviving worker. Should NOT remain at 0 if
# traffic is being routed correctly. Flat-zero after failover == routing is broken.
avg by (gpu_uuid) (DCGM_FI_DEV_GPU_UTIL{Hostname!=""})
```

> Note: `chatcat_worker_in_flight_requests`, `chatcat_stream_terminations_total`, and `chatcat_ttft_seconds_bucket` are names chosen to match the mod-104 conventions. In your stack, substitute the equivalents from your GenAI OTel pipeline. The DCGM metric names are standard across DCGM 3.x.

### 2.6 Abort conditions (connected to the Exercise 01 charter)

| Signal                                      | Abort threshold                       |
|---------------------------------------------|---------------------------------------|
| Gateway 5xx rate                            | > 2% for 1 min                        |
| TTFT p95 vs 7-day baseline                  | > 3x for 2 min                        |
| In-flight requests                          | drops to 0 for > 15 s                 |
| Streaming-abort rate                        | > 20% for 1 min                       |
| Replacement worker Ready time               | > 90 s after kill                     |

In Chaos Mesh 2.7+ these can be expressed as **StatusCheck** probes on the Workflow:

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StatusCheck
metadata:
  name: abort-on-ttft-spike
  namespace: chaos-mesh
spec:
  intervalSeconds: 15
  failureThreshold: 2
  mode: Continuous
  type: HTTP
  http:
    url: "http://prometheus.monitoring.svc.cluster.local:9090/api/v1/query"
    method: GET
    body: ""
    # Query returns a vector that is non-empty when TTFT p95 > 3x baseline.
    # If non-empty for failureThreshold consecutive polls, StatusCheck fails and the
    # parent Workflow aborts, undoing cordon + stopping further kills.
```

Attach the StatusCheck as a sibling of the eviction-sequence in the Workflow's `templates` so an abort uncordons the node and halts the remaining steps.

### 2.7 Expected observations

For `exp-worker-sigterm-drain`:
- Replica count 2 → 1 → 2 within 60 s.
- Streaming-abort rate rises briefly (requests that were mid-generation), then returns to baseline. The rise is **expected**: drain means "abort cleanly," not "wait for completion."
- TTFT p95 unchanged on the surviving worker.
- 5xx at gateway stays at baseline (clients that retry on `aborted` land on the surviving worker and succeed).
- DCGM GPU-util on the surviving worker increases; new pod's GPU util rises when it becomes Ready.

For `exp-worker-sigkill`:
- Replica count 2 → 1 → 2 within 60 s.
- Streaming-abort rate spikes **and** some fraction appears as `upstream_error` at the gateway (clients that had no retry budget, or whose retry policy forbids retrying write-side operations).
- TTFT p95 briefly worsens on the surviving worker if it is saturation-bound.
- The gap between SIGKILL behavior and SIGTERM behavior is the real learning: it quantifies the user-visible cost of losing drain.

For `exp-gpu-node-eviction`:
- Replica count 2 → 0 → 2 (when the node has all workers; otherwise 2 → 1 → 2).
- A brief window at 0 Ready workers is possible and is the most important case to observe — do current clients get a clean error, or do they hang?
- Scheduler places the replacement on a non-cordoned node with GPU capacity. If no other GPU node exists, the experiment **should hang**; that is a capacity finding, not a chaos failure.

### 2.8 Framework mapping

- **NIST AI RMF MANAGE 4.1** — post-deployment monitoring processes. The experiment verifies that MANAGE 4.1 instrumentation (TTFT, 5xx, in-flight) actually responds to the fault.
- **NIST AI RMF MEASURE 2.7** — continuous testing of AI system robustness. Worker-crash and GPU-eviction tests are concrete instances.
- No specific OWASP ML Top 10 or MITRE ATLAS mapping — these are compute-availability faults, not AI-specific threats. Keep the mapping honest.

## 3. Validation steps

1. **Pre-flight: baseline 30 min.** Run a steady load (e.g., `vegeta` or your own load client) at your normal p95 for 30 min with no chaos. Record all steady-state signals; this is your baseline.
2. **Run SIGTERM/drain experiment.** Apply `exp-worker-sigterm-drain.yaml`. Observe all six signals above. Expect clean drain behavior as described.
3. **Diff vs baseline.** Streaming-abort rate rises, 5xx does not. If 5xx rises on drain, the gateway retry policy is wrong — fix that before running SIGKILL.
4. **Run SIGKILL experiment.** Apply `exp-worker-sigkill.yaml`. Observe all signals.
5. **Diff drain vs kill.** The additional 5xx / upstream_error rate on SIGKILL vs drain is the "cost of losing drain." Document it in the run report.
6. **Node eviction workflow.** Apply `exp-gpu-node-eviction.yaml`. Watch the cordon, kill, and replacement land on another node. Uncordon the original node when the workflow completes.
7. **Abort drill.** Deliberately lower `failureThreshold` on `abort-on-ttft-spike` to 1 and trigger a small TTFT bump; verify the workflow aborts and uncordons.
8. **Cleanup.** `kubectl -n chaos-mesh delete workflow exp-gpu-node-eviction` and `kubectl uncordon <node>` (belt-and-suspenders) after each run.

## 4. Rubric

| Criterion                                                                           | Pass bar | Weight |
|-------------------------------------------------------------------------------------|---------|--------|
| Target workload has drain hook + terminationGracePeriodSeconds >= longest request    | yes/no  | 3      |
| Experiments for both SIGTERM/drain and SIGKILL, run in that order                    | yes/no  | 2      |
| Node-eviction experiment uses a workflow (cordon -> kill -> wait), not a single PodChaos | yes/no  | 2      |
| Steady-state includes an AI-specific signal (TTFT, in-flight, streaming-abort)       | yes/no  | 3      |
| Abort conditions are machine-checked via StatusCheck or equivalent probe             | yes/no  | 2      |
| Run report differentiates SIGTERM vs SIGKILL cost in user-visible terms              | yes/no  | 2      |
| DCGM metric observed on the surviving worker to confirm routing                      | yes/no  | 2      |
| Framework mapping present; AI-specific threats not overclaimed                       | yes/no  | 1      |
| Cleanup steps documented (uncordon + delete workflow)                                | yes/no  | 1      |
| Experiment manifests parameterized (namespace + label), not hardcoded                | yes/no  | 2      |

Pass bar: >= 15 / 20 and no 0 on any weighted-2-or-more category.

## 5. Common mistakes

- **No drain hook on the worker.** SIGTERM becomes effectively SIGKILL because the serving process ignores it. The experiment passes but production still drops streams. Fix: `preStop` with a drain script + readiness-gate flip.
- **`terminationGracePeriodSeconds` shorter than longest in-flight budget.** Kubelet SIGKILLs the pod after grace expires regardless of drain. Set grace >= longest expected generation time; for streaming, 45–120 s is realistic.
- **Running SIGKILL before SIGTERM.** Mixes two failure modes. Always run graceful first; SIGKILL's extra damage then quantifies the value of drain.
- **No streaming-abort metric.** Without `chatcat_stream_terminations_total`, a drained worker looks indistinguishable from a worker that silently dropped streams. This is the single most important AI-specific signal in this exercise.
- **Treating "replica count recovered" as success.** Kubernetes considers a Deployment healthy when replicas match desired. Users consider it healthy when their request succeeded. The two are not the same.
- **Running node eviction with no other GPU nodes.** The experiment will hang at "waiting for replacement pod." That is a capacity gap, not an experiment failure — but learners often misread it. Pre-flight: `kubectl get nodes -l accelerator=nvidia-tesla-a100` must return > 1.
- **Forgetting to uncordon.** A cordon left behind means the autoscaler quietly moves workload elsewhere forever. Always uncordon in a `wait-recovery` or `on-failure` step of the workflow.
- **Overclaiming the Xid simulation.** `gpu-burn` is thermal/power stress, not an ECC-error injection. Call it out as a mimic, not a faithful Xid replay.
- **Abort based on gut, not signal.** If the on-call aborts because "this feels bad," the chaos program is theater. Machine-checked abort via StatusCheck is the point.

## 6. References

- Chaos Mesh PodChaos — https://chaos-mesh.org/docs/simulate-pod-chaos-on-kubernetes/
- Chaos Mesh Workflow — https://chaos-mesh.org/docs/create-chaos-mesh-workflow/
- Chaos Mesh StatusCheck — https://chaos-mesh.org/docs/define-status-check/
- Kubernetes pod lifecycle: termination with preStop — https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination
- Kubernetes node drain — https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/
- NVIDIA DCGM metrics — https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-api/dcgm-api-field-ids.html
- NVIDIA DCGM Xid error reference — https://docs.nvidia.com/deploy/xid-errors/index.html
- Principles of Chaos Engineering — https://principlesofchaos.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
