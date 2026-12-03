# Exercise 02 — Chaos Mesh (or LitmusChaos) Base Install and First Experiment — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-02-chaos-mesh-or-litmus-base-install-and-first-experiment.md`.

## 1. Solution overview

The exercise asks the learner to install a chaos-engineering control plane on a Kubernetes cluster, run one minimal experiment end-to-end, and prove the result with observability. The reference solution uses **Chaos Mesh** as the primary path (CNCF Incubating project, widely used in AI/platform fleets) and gives a **LitmusChaos** equivalent for teams that prefer its workflow-centric model.

The solution has four deliverables:

1. A reproducible install of Chaos Mesh in its own namespace, scoped by RBAC.
2. One minimal experiment — a `PodChaos` targeting a deliberately-deployed `chatcat-echo` workload (not a real service).
3. A Prometheus signal that shows the injection firing and the recovery completing.
4. A short run report (hypothesis → observed → abort decision) that is reusable as the template for later experiments in this module.

"First experiment" is intentionally non-AI-specific: proving the control plane works is a prerequisite for the GPU / provider / retrieval experiments in exercises 03–05. Trying to debug the installation at the same time as a GPU-eviction test is the mistake this exercise is designed to prevent.

Prerequisites assumed:

- Kubernetes 1.28+ with `kubectl` admin access to a non-production cluster (kind, minikube, k3s, or a dev cluster all work).
- Helm 3.x on the workstation.
- Prometheus and a Grafana (or equivalent dashboarding) already scraping the cluster.
- Cluster must allow privileged pods in the Chaos Mesh namespace (Chaos Mesh daemonsets need host-level access to inject faults).

## 2. Worked implementation

### 2.1 Install — Chaos Mesh (primary path)

```bash
# namespace + helm repo
kubectl create namespace chaos-mesh
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm repo update

# install. --set dashboard.create=true gives you the web UI for inspection only.
# Dashboard is NOT exposed externally in this install; port-forward when needed.
helm install chaos-mesh chaos-mesh/chaos-mesh \
  --namespace chaos-mesh \
  --version 2.7.x \
  --set chaosDaemon.runtime=containerd \
  --set chaosDaemon.socketPath=/run/containerd/containerd.sock \
  --set dashboard.create=true \
  --set dashboard.securityMode=true
```

> Note: `chaosDaemon.runtime` and `socketPath` depend on the node's container runtime. The values above are for containerd on common distros. For CRI-O or Docker, consult the Chaos Mesh install docs for the matching values. Pin the chart version (`--version`) to a specific minor release; Chaos Mesh ships breaking CRD changes across minors.

Verify the install:

```bash
kubectl -n chaos-mesh get pods
# Expect: chaos-controller-manager, chaos-daemon (one per node), chaos-dashboard, all Running

kubectl get crds | grep chaos-mesh.org
# Expect: podchaos.chaos-mesh.org, networkchaos.chaos-mesh.org, iochaos.chaos-mesh.org, ...
```

### 2.2 Install — LitmusChaos (alternative path, pick one)

```bash
helm repo add litmuschaos https://litmuschaos.github.io/litmus-helm/
helm repo update

kubectl create namespace litmus
helm install chaos litmuschaos/litmus \
  --namespace=litmus \
  --version 3.x.x \
  --set portal.frontend.service.type=ClusterIP
```

Then install the chaos experiments bundle:

```bash
# applies the Litmus ChaosExperiment CRs for the default fault library
kubectl apply -f https://hub.litmuschaos.io/api/chaos/3.x.x?file=charts/generic/experiments.yaml \
  -n litmus
```

> Note: Litmus 3.x restructured its CRDs (ChaosEngine → Workflows / ChaosHub). If following Litmus docs, pick 2.x or 3.x consistently — do not mix. Version-check the URL above against the Litmus Hub before applying.

### 2.3 Deploy the target workload

A deliberately-deployed `chatcat-echo` Deployment is used so the first experiment cannot damage anything real. It is a tiny HTTP echo server with a readiness probe, plus a ServiceMonitor so Prometheus will scrape request counters emitted by a sidecar.

```yaml
# chatcat-echo.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: chatcat-chaos-target
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatcat-echo
  namespace: chatcat-chaos-target
  labels:
    app: chatcat-echo
    chaos-ok: "true"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chatcat-echo
  template:
    metadata:
      labels:
        app: chatcat-echo
        chaos-ok: "true"
    spec:
      containers:
        - name: echo
          image: ealen/echo-server:0.9.2
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 2
            periodSeconds: 2
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits:   { cpu: 200m, memory: 128Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: chatcat-echo
  namespace: chatcat-chaos-target
spec:
  selector:
    app: chatcat-echo
  ports:
    - port: 80
      targetPort: 80
```

The `chaos-ok: "true"` label is the selector all experiments in this module will use. Combined with the namespace restriction in the chaos-controller-manager's values, this is the mechanical guarantee that nothing outside the target namespace can be hit.

### 2.4 First experiment — PodChaos (pod-kill)

```yaml
# exp-first-podkill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: exp-first-podkill
  namespace: chaos-mesh
spec:
  action: pod-kill
  mode: one                       # one pod per round, not all at once
  duration: "30s"
  selector:
    namespaces:
      - chatcat-chaos-target
    labelSelectors:
      app: chatcat-echo
      chaos-ok: "true"
  scheduler:
    cron: "@every 2m"             # fire every 2 minutes for the window below
---
apiVersion: chaos-mesh.org/v1alpha1
kind: Schedule
metadata:
  name: exp-first-podkill-schedule
  namespace: chaos-mesh
spec:
  schedule: "@every 2m"
  historyLimit: 2
  concurrencyPolicy: Forbid
  type: PodChaos
  podChaos:
    action: pod-kill
    mode: one
    duration: "30s"
    selector:
      namespaces: [chatcat-chaos-target]
      labelSelectors:
        app: chatcat-echo
        chaos-ok: "true"
```

Single-run invocation (preferred for the first experiment; delete the Schedule once validated):

```bash
kubectl apply -f exp-first-podkill.yaml
kubectl -n chaos-mesh get podchaos exp-first-podkill -o yaml
kubectl -n chatcat-chaos-target get pods -w   # watch one pod terminate and a new one come up
```

Expected behavior:

- Chaos Mesh's chaos-daemon on the node containing the chosen pod issues the kill.
- `kubectl get pods -w` shows one of the three `chatcat-echo` pods go `Terminating`, then a new pod spins up to replace it.
- `kube_deployment_status_replicas_available` dips from 3 → 2 for 2–8 seconds, then recovers.
- No 5xx observed at the Service level, because two replicas remained Ready. If 5xx appear, the Service `publishNotReadyAddresses` is misconfigured, or the readiness probe grace is too short.

### 2.5 Observation — three queries that prove the experiment ran

Run these in Prometheus (or forward into your Grafana board). All three should move visibly in the 30s around the injection and recover within ~10s.

```promql
# 1. Available replica count — primary steady-state signal for a stateless deployment.
kube_deployment_status_replicas_available{
  namespace="chatcat-chaos-target",
  deployment="chatcat-echo"
}

# 2. Pod restart count on the target — proves the kill landed.
sum by (pod) (
  increase(kube_pod_container_status_restarts_total{
    namespace="chatcat-chaos-target"
  }[10m])
)

# 3. Chaos Mesh's own counter — proves the control plane fired the fault.
sum by (experiment) (
  chaos_mesh_experiments{
    namespace_of_experiment="chaos-mesh",
    name="exp-first-podkill"
  }
)
```

> Note: `chaos_mesh_experiments` is exported by the chaos-controller-manager. Metric name and labels differ between 2.5.x and 2.7.x; verify against `kubectl -n chaos-mesh port-forward svc/chaos-mesh-controller-manager-metrics-service 10080:10080` and `curl localhost:10080/metrics`.

### 2.6 Run report (template, reusable for later exercises)

```markdown
# Run report — exp-first-podkill — <date>

## Hypothesis
Killing one `chatcat-echo` pod does not move the service's steady-state signals outside
threshold: replica-available-count dips briefly, no 5xx leak, recovery under 30s.

## Setup
- Chaos Mesh 2.7.x, PodChaos action=pod-kill, mode=one, duration=30s.
- Target: chatcat-chaos-target namespace, label app=chatcat-echo, 3 replicas.
- Window: single injection at <HH:MM>.

## Observed
- kube_deployment_status_replicas_available: 3 -> 2 at HH:MM:03, back to 3 at HH:MM:11.
- Pod restart counter: 1 new restart on pod chatcat-echo-xxxx.
- chaos_mesh_experiments: counter increment on exp-first-podkill.
- 5xx rate at the Service: 0 (unchanged).
- chatcat-echo synthetic client (if run): 0 failed requests over the window.

## Decision
Pass. No steady-state breach. Experiment is a valid "smoke test" for later experiments.
Delete the Schedule; keep the PodChaos manifest in-repo under experiments/ as a baseline.

## Follow-ups
- Add chaos_mesh_experiments to the chaos-reports dashboard panel.
- Promote this exact pod-kill to the chaos-ok workload used by exercises 03-05.
```

### 2.7 RBAC and safety guardrails

Chaos Mesh's defaults are permissive for development. For anything beyond a throwaway kind cluster, apply:

```yaml
# allowed-namespaces.yaml  (ConfigMap read by chaos-controller-manager at start-up)
apiVersion: v1
kind: ConfigMap
metadata:
  name: chaos-mesh-allowed-namespaces
  namespace: chaos-mesh
data:
  # Only these namespaces can be targeted by any chaos experiment in this cluster.
  allowed: "chatcat-chaos-target"
```

Pair with the Helm flag `--set controllerManager.clusterScoped=false` and `--set controllerManager.targetNamespace=chatcat-chaos-target` so the controller cannot act outside the target namespace even if a manifest tries to. For LitmusChaos the equivalent is a namespace-scoped `ChaosServiceAccount` + ClusterRoleBinding restricted to the target namespace.

Create a dedicated RBAC role for chaos operators:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: chaos-operator
rules:
  - apiGroups: ["chaos-mesh.org"]
    resources: ["*"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  # No access to core APIs. Chaos operators do not need cluster-admin.
```

A human in "chaos operator" has enough rights to design and run experiments, and zero rights to delete a user Deployment. This is the practical implementation of the blast-radius principle from exercise 01.

## 3. Validation steps

1. **Install sanity.** `kubectl -n chaos-mesh get pods` shows all pods Running; `kubectl get crds | grep chaos-mesh.org` lists at least PodChaos, NetworkChaos, IOChaos.
2. **Controller scope.** `kubectl -n chaos-mesh get deploy chaos-controller-manager -o yaml | grep -A2 args` shows `--target-namespace=chatcat-chaos-target` (or your equivalent). Attempting to create a `PodChaos` in another namespace fails or is ignored.
3. **Dashboard reachability.** `kubectl -n chaos-mesh port-forward svc/chaos-dashboard 2333:2333` renders the UI at `localhost:2333`. If `dashboard.securityMode=true` was set, token-based login is enforced.
4. **Injection.** Apply `exp-first-podkill.yaml`; within 30 seconds, `kubectl -n chatcat-chaos-target get pods -w` shows exactly one pod terminate and be replaced. Prometheus `kube_deployment_status_replicas_available` dips and recovers.
5. **Recovery.** 30s after the kill, replica count is back to 3 and there are no stuck `Terminating` pods.
6. **Audit trail.** `kubectl -n chaos-mesh get events --field-selector involvedObject.name=exp-first-podkill` shows the Chaos Mesh events (`Started`, `Applied`, `Recovered`).
7. **Safety guardrail.** Create a PodChaos whose selector targets `kube-system` (do this in a test file, do NOT apply it to prod). On a correctly-scoped controller, the create is rejected or the experiment never fires on a kube-system pod.
8. **Reversibility drill.** `kubectl -n chaos-mesh delete podchaos exp-first-podkill` while a scheduled run is mid-cycle; verify no further injections and that a terminated pod is replaced normally.

## 4. Rubric

| Criterion                                                                        | Pass bar | Weight |
|----------------------------------------------------------------------------------|---------|--------|
| Chaos Mesh (or Litmus) installed with pinned version                              | yes/no  | 2      |
| Controller scoped to a named target namespace, not cluster-wide                   | yes/no  | 3      |
| Target workload is a deliberate chaos-safe deployment, not a production service   | yes/no  | 3      |
| Experiment manifest in-repo, declarative, has duration + selector + mode          | yes/no  | 2      |
| Observation includes at least one chaos-controller metric and one target metric   | yes/no  | 2      |
| Run report template filled: hypothesis, observed, decision                        | yes/no  | 2      |
| RBAC: operators cannot touch core API resources outside chaos CRDs                | yes/no  | 2      |
| Reversibility shown: delete-while-running leaves no orphaned faults               | yes/no  | 1      |
| Dashboard access is non-default (not exposed externally without auth)             | yes/no  | 1      |
| Docs include the specific chart / CRD versions used                               | yes/no  | 2      |

Pass bar: >= 15 / 20 and no 0 on any weighted-2-or-more category.

## 5. Common mistakes

- **Installing cluster-wide.** Default Helm values let the controller target any namespace. One stray manifest and a chaos-mesh operator can delete kube-system pods. Fix: `clusterScoped=false` + `targetNamespace=...` + an `allowed-namespaces` ConfigMap.
- **Running the first experiment on a real service.** The purpose of the first experiment is to validate the control plane, not the target. Real services enter scope in exercise 03 onward.
- **No label selector hygiene.** Experiments that select by namespace only hit everything in that namespace. Always combine namespace + label (e.g., `chaos-ok: "true"`) so adding a new deployment to the namespace does not silently include it.
- **No duration.** PodChaos without `duration` runs until deleted. For a smoke test, 30s is enough.
- **Exposing the dashboard.** The default chart creates a Service of type ClusterIP, but some teams Ingress it for convenience. Do not. The dashboard is admin-level; port-forward when you need it.
- **Mismatched container runtime.** `chaosDaemon.runtime=docker` on a containerd cluster produces cryptic injection failures. Check `kubectl get nodes -o wide` for the runtime.
- **Skipping the run report.** The report template becomes the reusable artifact for the rest of the module. Teams that skip it have no durable record of "we ran this and here is what happened."
- **Mixing Chaos Mesh with Litmus on the same cluster.** Both install daemonsets. They do not coordinate. Pick one for this cluster; the alternative install path is for teams who have already standardized on the other.
- **Forgetting to delete the Schedule after validation.** A `@every 2m` pod-kill left running against prod-shaped traffic is a self-inflicted outage. Delete after the first run; re-apply deliberately when you are ready.

## 6. References

- Chaos Mesh documentation — https://chaos-mesh.org/docs/
- Chaos Mesh install guide — https://chaos-mesh.org/docs/production-installation-using-helm/
- Chaos Mesh PodChaos reference — https://chaos-mesh.org/docs/simulate-pod-chaos-on-kubernetes/
- LitmusChaos documentation — https://docs.litmuschaos.io/
- Litmus Chaos Hub — https://hub.litmuschaos.io/
- CNCF Chaos Engineering landscape — https://landscape.cncf.io/guide#orchestration-management--chaos-engineering
- Principles of Chaos Engineering — https://principlesofchaos.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
