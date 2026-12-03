# Exercise 01 — Principles of Chaos, Adapted to Your AI Fleet — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-01-principles-of-chaos-adapted-to-ai.md`.

## 1. Solution overview

The exercise asks the learner to translate the five Principles of Chaos Engineering — hypothesis around steady-state, vary real-world events, run in production, automate continuously, minimize blast radius — into a concrete, written charter for an AI fleet. "AI fleet" here means model-backed services (RAG, chat, agentic, batch) that share dependencies on GPU inference, a vector store, a cache, and one or more external model providers.

The reference answer is a **written chaos program charter** plus a **portfolio of five candidate experiments**, not code. The charter must do four things that generic chaos programs fail at when applied naively to AI:

1. Define steady-state in **product-quality terms**, not just infrastructure terms. CPU and latency are necessary but insufficient for a model-backed system.
2. Pick **failure modes that are AI-specific** (provider timeouts, cache cold starts, GPU eviction, embedding staleness) alongside classical failure modes.
3. Set a **blast-radius ladder** that handles non-determinism — a single injection can surface a long-tail quality regression, so rollback must be tied to quality signals, not only latency and errors.
4. Map every experiment back to a **framework control** (NIST AI RMF function, OWASP ML Top 10 risk) so the program is auditable, not hobbyist.

The worked answer below is one correct instance of such a charter for a fictional product. The rubric in §4 evaluates any learner submission against the same structural asks.

> Standards cited in this exercise are: Principles of Chaos Engineering (principlesofchaos.org) as the methodological frame; NIST AI RMF 1.0 for mapping; OWASP Machine Learning Security Top 10 and MITRE ATLAS for AI-specific failure classes.

## 2. Worked implementation

### 2.1 Charter — illustrative AI fleet "chatcat"

```markdown
# chatcat — Chaos Engineering Charter (v1)

## Scope
- In scope: chatcat-gateway, chatcat-rag-worker, chatcat-embedding-indexer,
  chatcat-safety-filter, their supporting Redis + vector store + hosted model providers.
- Out of scope (v1): data-labeling pipeline, offline training, nightly eval harness.
  These are observed, not perturbed, in v1. They enter scope in v2.

## Steady-state hypothesis
chatcat is in steady state when **all five** of the following hold over a 30-minute window:

| Dimension   | Signal                                                                 | Threshold                   |
|-------------|------------------------------------------------------------------------|-----------------------------|
| Serving     | p95 TTFT per route                                                     | <= 2x 7-day baseline        |
| Serving     | 5xx + provider-error rate                                              | <= 0.5% of requests         |
| Quality     | Groundedness pass rate on sampled stream (hourly judge)                | >= 92%                      |
| Quality     | Refusal / safety-filter false-positive rate on canary prompts          | <= 3%                       |
| Cost        | $/1k requests rolling 1h                                               | <= 1.3x 7-day baseline      |

A chaos experiment that moves **any** of these past threshold for the matched duration
breaches steady state and triggers automatic rollback. Serving-only steady states are
insufficient for an AI fleet: a model can return 200 OK with wrong answers forever.

## Varied real-world events (initial portfolio)
Priorities are picked from historical incidents, vendor status pages, and the OWASP ML
Top 10 / MITRE ATLAS threat catalogs — not from what is easiest to inject.

| Experiment ID | Failure mode                                     | Why it matters                                                                 |
|---------------|--------------------------------------------------|--------------------------------------------------------------------------------|
| exp-1         | Hosted-provider slow response (p99 -> 30s)        | Most frequent real incident class (3 of last 6 pages)                          |
| exp-2         | GPU worker evicted mid-inference                  | Spot-instance cost pressure means this will happen in prod                     |
| exp-3         | Vector-store read returns empty / stale snapshot  | Indexer replication lag has already caused hallucination spikes once          |
| exp-4         | Prompt / response cache poisoned with malformed JSON | Classical cache failure mode; untested on this stack                        |
| exp-5         | Provider returns well-formed but off-policy text  | OWASP ML03 (model output manipulation) + ATLAS evasion — detection, not perf |

Each experiment has a one-page design doc (exp-1.md etc.) with the hypothesis, the
specific injector, the measured dimensions, and the rollback trigger.

## Running in production
- v1 runs in **shadow-of-prod** (production traffic mirrored to a chaos cell that is
  not the serving fleet). All five experiments must pass there before any production run.
- v2 promotes exp-1, exp-2, exp-3 to a 1% production cell, during business hours only,
  with on-call engaged and a visible banner on the status page.
- v3 adds a scheduled "chaos-friday" run of the full portfolio at 10% blast radius,
  behind a feature-flag kill switch.

## Automation and continuous practice
- Experiments are expressed as Chaos Mesh (or LitmusChaos) manifests in-repo.
- A nightly job runs the v1 shadow suite and publishes a PDF report (red/green per
  dimension) to the chaos-reports channel.
- Gameday cadence: once per quarter, alternating on-call rotation drives a live
  (not shadow) run of the next experiment on the promotion ladder.

## Blast radius minimization
- Every manifest declares: target namespace, label selector, traffic slice (%),
  duration, and *abort conditions* tied to the steady-state table above.
- Default abort: any one steady-state dimension breaches for 2 consecutive minutes.
- Hard kill: any two dimensions breach simultaneously, OR any single dimension
  breaches at the SEV-1 threshold (e.g., p95 TTFT > 5x baseline).
- No experiment runs without an owner on call. Owner is a human, not a team DL.

## Framework mapping
| Experiment | NIST AI RMF function     | OWASP ML Top 10 / ATLAS                                   |
|------------|--------------------------|-----------------------------------------------------------|
| exp-1      | MANAGE 4.1, MEASURE 2.6  | (dependency resilience, not AI-specific)                  |
| exp-2      | MANAGE 4.1               | (compute availability, not AI-specific)                   |
| exp-3      | MEASURE 2.4, MANAGE 4.1  | OWASP ML02 Data Poisoning (retrieval surface)             |
| exp-4      | MEASURE 2.6              | (cache integrity, not AI-specific)                        |
| exp-5      | MEASURE 2.7, GOVERN 1.4  | OWASP ML03 Model Output Manipulation; ATLAS evasion       |
```

### 2.2 Decision rationale

**Why steady state has a quality dimension.** The first Principle of Chaos ("build a hypothesis around steady-state behavior") requires an operational definition of "working." For a model-backed service, "working" includes "answers are grounded and on-policy," not only "returns a 200 within 2 seconds." If the charter's steady state is purely infra, a successful chaos run can land the fleet in a quiet, fast, wrong state and call that "no steady-state deviation." That is the failure mode the groundedness and refusal signals block.

**Why five experiments, not twenty.** Chaos programs that launch with a long catalog die in review backlog. Five is the minimum that covers the four distinct AI failure surfaces (provider, compute, retrieval, output) with one reserve slot (cache integrity) that spans classical and AI contexts. Additional experiments earn their slot by referencing a real incident or a framework control that is not yet covered.

**Why shadow-of-prod before prod.** Non-determinism in LLM outputs means a single injection may surface a long-tail regression invisible in staging. Shadow-of-prod gets realistic traffic shape and realistic quality signals without user exposure. The promotion ladder (shadow → 1% prod → 10% prod chaos-friday) matches the fifth principle (minimize blast radius) applied to a system whose failure modes are harder to roll back than a web service — a bad response is already served to the user; you cannot un-send it.

**Why map every experiment to a framework.** NIST AI RMF, OWASP ML Top 10, and MITRE ATLAS are the three canonical catalogs an auditor will reach for. Requiring a mapping on authorship forces the chaos portfolio to cover *risk*, not just *fun chaos*, and gives the program a defensible answer to "why are we running this on production?"

**Why exclude training and labeling in v1.** Those surfaces have different failure physics (dataset versioning, label drift, multi-day feedback loops) and their steady-state definition is different (offline evaluation, not online SLO). Mixing them into v1 forces the charter to be twice as complicated for no additional signal. They promote to v2 after v1 is green for a quarter.

### 2.3 How to use this charter as a reviewer

A learner submission is **adequate** if it contains:

- A steady-state hypothesis that includes **at least one** quality or safety signal beyond infra SLOs.
- A portfolio with **at least one** experiment per failure surface (provider, compute, retrieval, output) — four at minimum, five preferred.
- A promotion ladder that includes a non-prod step before prod.
- Explicit abort conditions tied to the steady-state hypothesis.
- A framework mapping row for every experiment.

A submission that only lists infra experiments (pod kill, network loss, CPU stress) and declares victory is **inadequate**, regardless of how polished the YAML is, because it answers the generic chaos exercise, not the AI-specific one.

## 3. Validation steps

1. **Trace steady-state → signal → source.** For every entry in the steady-state table, point at the Prometheus / Honeycomb / Loki query (or equivalent) that produces it. A dimension with no query is theatrical.
2. **Trace experiment → abort condition.** For each experiment, confirm there is at least one steady-state dimension whose breach will automatically abort the run. Experiments that only abort on manual judgment do not satisfy the principle of blast-radius minimization.
3. **Trace experiment → framework.** For each experiment, open the referenced NIST AI RMF subcategory or OWASP risk and confirm the mapping is defensible, not decorative.
4. **Dry-run the promotion ladder.** Walk a reviewer through what changes between v1 shadow, v2 1% prod, and v3 10% prod. Non-identical rollback plans across stages is a red flag.
5. **Independent review.** Hand the charter to someone outside the chaos team (model platform, SRE, security) and ask: "If I ran exp-5 tomorrow at 10% in prod, what breaks for users?" If the answer requires speculation, the charter has not described blast radius well enough.

## 4. Rubric

| Criterion                                                                         | Pass bar | Weight |
|-----------------------------------------------------------------------------------|---------|--------|
| Steady-state hypothesis includes >= 1 quality / safety dimension beyond infra     | yes/no  | 3      |
| Each steady-state dimension points at a named signal + threshold                  | yes/no  | 2      |
| Portfolio covers provider, compute, retrieval, and output failure surfaces        | yes/no  | 3      |
| Each experiment states hypothesis, injector, measured dimensions, abort trigger   | 0-2 ea  | 2      |
| Promotion ladder includes a non-prod stage before prod + explicit abort per stage | yes/no  | 2      |
| Framework mapping for every experiment (NIST AI RMF / OWASP / ATLAS)              | yes/no  | 2      |
| Scope section explicitly lists exclusions with rationale                          | yes/no  | 1      |
| Ownership and on-call engagement documented per experiment                        | yes/no  | 1      |
| Gameday / continuous-practice cadence is specified, not implied                   | yes/no  | 1      |
| Charter is written to be read by a non-chaos engineer                             | 0-2     | 1      |

Pass bar: >= 13 / 20 and no 0 in a weighted category.

## 5. Common mistakes

- **Infra-only steady state.** The charter defines "working" as latency + error rate. The fleet can return fast, confident, wrong answers through the entire experiment and no abort fires. Fix by adding a groundedness / refusal / canary-eval signal.
- **"Production only" absolutism.** The second principle says vary real-world events; the fourth says automate; the fifth says minimize blast radius. For AI systems, where the output is user-visible and non-deterministic, running *first* in shadow-of-prod respects all three, not the first alone.
- **Pod-kill as the whole portfolio.** Killing pods is cheap and visible but covers one small failure surface. Provider timeouts, retrieval staleness, and output drift are where AI-specific failures live.
- **No abort trigger.** Learners sometimes list the steady-state hypothesis and the experiments but forget to connect them. Chaos Mesh / LitmusChaos both support probe-based abort; use it.
- **Framework mapping as window-dressing.** A row that says "NIST AI RMF" with no subcategory is worth nothing. The mapping should reference a specific subcategory (e.g., MEASURE 2.4) that an auditor can open and read.
- **Overclaiming prod-grade on v1.** A learner declares the charter "prod-ready" while the only run so far was a shadow run. The charter should state what evidence is required to promote between stages.
- **Ignoring cost as a steady-state dimension.** Model providers meter per-token; a chaos experiment that triggers heavy retry loops can quietly 10x the day's spend. A cost dimension in steady state catches this.
- **Secrecy.** Running chaos without engaging on-call or without a visible banner on the status page converts a chaos experiment into a self-inflicted incident. Rolling comms is a prerequisite, not a nice-to-have.

## 6. References

- Principles of Chaos Engineering — https://principlesofchaos.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook — https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- CNCF Chaos Engineering landscape overview — https://landscape.cncf.io/guide#orchestration-management--chaos-engineering
- Chaos Mesh documentation — https://chaos-mesh.org/docs/
- LitmusChaos documentation — https://docs.litmuschaos.io/
