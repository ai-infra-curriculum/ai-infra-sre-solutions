# Exercise 06 — Chaos as Continuous Practice: Gameday Shape — Reference Solution

Paired learning file: `lessons/mod-109-chaos-engineering-for-ai/exercises/exercise-06-chaos-as-continuous-practice-gameday-shape.md`.

## 1. Solution overview

The exercise asks the learner to turn the one-off experiments authored in exercises 02–05 into a **durable continuous-practice program**: how a team runs gamedays, how it feeds findings back into runbooks and SLOs, and how it reports to the people who pay the bill. This is the fourth Principle of Chaos ("automate experiments to run continuously") rendered as an operating model, not as cron.

The reference answer has three deliverables:

1. A **gameday shape** — a reusable agenda, role assignments, and timing for a 2-hour live chaos session.
2. A **worked gameday example** — a filled-in agenda for `exp-provider-slow` (from exercise 04) with pre-read, timeline, and findings.
3. A **continuous-practice operating model** — cadence, chaos backlog, how findings feed runbooks / SLOs / fixtures (the back-feed discipline from mod-108 exercise 05), and the quarterly report that sells the program to leadership.

The invariant that distinguishes an AI gameday from a classical one: **quality is a first-class finding type.** Classical chaos gamedays produce reliability findings (retry budget wrong, replica count too low). AI chaos gamedays also produce *trust* findings (groundedness dips below contract on fallback, UI does not show "retrieval degraded" marker). The report, backlog, and routing must treat both as real work.

> Standards referenced: Principles of Chaos Engineering (automate continuously, minimize blast radius); NIST AI RMF GOVERN 1.4 (continuous improvement), MANAGE 4.3 (periodic review processes); OWASP ML Top 10 as a checklist for which quality findings have security implications.

## 2. Worked implementation

### 2.1 Gameday shape — the 2-hour template

```markdown
# chatcat Chaos Gameday — <experiment-id> — <YYYY-MM-DD>

## Timing
| T+     | Minutes | Phase               |
|--------|---------|---------------------|
| 0:00   | 15      | Pre-read & roles    |
| 0:15   | 15      | Baseline window     |
| 0:30   | 45      | Chaos window        |
| 1:15   | 15      | Recovery & cleanup  |
| 1:30   | 20      | Hot-wash            |
| 1:50   | 10      | Findings capture    |
| 2:00   | ---     | End                 |

## Roles (two humans minimum; four is better)
- **Incident Commander (IC)** — runs the clock, calls aborts, makes the no-go / go call.
  MUST NOT also be the person who wrote the experiment.
- **Experimenter** — authored the manifest, applies and removes it. Has kubectl access
  only to the chaos namespace and the chaos-ok target.
- **Observer(s)** — watches steady-state signals; calls out breaches. For AI chaos, at
  least one observer is a model-platform or ML-eng, not infra SRE, to read the quality
  signals.
- **Scribe** — fills the findings template as the session runs. No tooling action.

A two-person minimum is IC + Experimenter + Scribe (last two merged). Do not run a
gameday solo; the whole point is an independent set of eyes on the abort decision.

## Pre-read (sent 24h before, read in the first 15 min)
- Experiment hypothesis (one paragraph).
- Manifest link + what gets injected.
- Steady-state table with thresholds (from Exercise 01 charter).
- Abort conditions (both machine-checked and human).
- Known-risk list (what happens if the experiment goes wrong; worst-case blast radius).
- Rollback steps (kubectl delete / uncordon / env-unset, in order).
- Comms plan: who announces to #ai-oncall before and after; status-page banner if prod.

## Baseline window (15 min)
- Confirm production traffic is nominal; abort if the fleet is currently paged on
  anything else. Running chaos during a real incident is strictly forbidden.
- Record the baseline values of every steady-state dimension. Screenshot or export CSV.
- IC says "baseline captured; ready to inject."

## Chaos window (45 min)
- Experimenter applies the manifest. Narrates aloud ("applying NetworkChaos delay 10s").
- Observers call out breaches with the signal name and a timestamp
  ("groundedness 91% -> 88% at T+32:15, still inside threshold").
- IC is the only person who calls "abort." Experimenter does not self-abort unless the
  injection has spread beyond the manifest's selector.
- Scribe timestamps every event in the findings template.

## Recovery & cleanup (15 min)
- Experimenter removes the manifest and any patched env vars.
- Observers confirm every steady-state signal returns to baseline.
- Any cordoned node is uncordoned. Any scheduled Workflow is deleted.

## Hot-wash (20 min)
- Walk the timeline with the full group (no laptop interrupts).
- Classify each observation: expected, surprising, broken, needs-followup.
- Explicitly ask: did the UI tell users what was happening? did the on-call page?

## Findings capture (10 min, before anyone leaves)
- Every finding has: title, severity (ticket/page/charter), owning team, suggested fix,
  back-feed target (runbook, SLO threshold, canary prompt, Chaos Mesh manifest).
```

### 2.2 Worked example — gameday for `exp-provider-slow`

```markdown
# chatcat Chaos Gameday — exp-provider-slow — 2026-11-14

## Roles
- IC: Priya K. (SRE lead). Not the experiment author.
- Experimenter: Marco D. (chaos team).
- Observer-infra: Lin Y. (SRE on-call shadow).
- Observer-quality: Rahul M. (model-platform on-call shadow).
- Scribe: Ada W. (new SRE, learning the gameday pattern).

## Pre-read
- Hypothesis: 10 s delay on egress to the primary provider engages the fallback,
  TTFT p95 stays below 2x baseline, 5xx (failover=none) stays below 2%, groundedness
  stays above 92%, cost burn below 3x.
- Manifest: exp-provider-slow.yaml (exercise 04 §2.2), applied in chaos-mesh ns against
  chatcat-provider-proxy with chaos-ok=true.
- Abort: 5xx>2% for 1m, TTFT>5x for 2m, groundedness<80% for 15m, cost>10x for 5m,
  OR fallback-engagement<10% for 5m while chaos is active.
- Comms: Marco posts in #ai-oncall at T-10m and T+2:00. No status-page banner;
  this run is on the 1% chaos cell, not full prod.

## Timeline (filled by scribe, abridged here)
- T+00:00 — pre-read walked, roles confirmed, IC takes clock.
- T+00:15 — baseline captured. TTFT p95 = 0.84s, 5xx = 0.1%, groundedness = 94%,
            cost rate = $0.12/min.
- T+00:30 — Marco applies exp-provider-slow.yaml.
- T+00:31 — Lin: "fallback engagement rising, 3% -> 48% in 60s, expected."
- T+00:33 — Lin: "5xx failover=none at 0.2%, baseline. good."
- T+00:33 — Rahul: "groundedness dropped to 88%, inside threshold but worth noting;
            fallback's grounding is weaker on retrieval-heavy prompts."
- T+00:36 — Ada: "cost rate 0.19/min, 1.6x, inside 3x."
- T+00:42 — Marco: "chaos still active per chaos_mesh_experiments counter."
- T+00:55 — Rahul: "UI does not surface that we are on fallback. User would not know."
- T+01:14 — IC: "no abort; experiment proceeded to full duration."
- T+01:15 — Marco removes the manifest; observers confirm recovery.
- T+01:19 — fallback engagement back to 3%; groundedness back to 94%; cost back to
            $0.13/min; TTFT p95 back to 0.88s. clean.

## Findings
1. **Fallback UI marker missing** (severity: ticket, owner: model-platform FE).
   Users served by the fallback have no indication of model change, which is both a
   trust problem and an OWASP ML03-adjacent risk (output characteristics change
   silently). Back-feed: UI story, plus a Chaos Mesh StatusCheck probe that asserts
   fallback-marker-emitted counter > 0 whenever fallback engagement > 20%.

2. **Fallback groundedness drops 6 points on retrieval-heavy prompts** (severity:
   ticket, owner: model-platform ML). Does not breach steady-state threshold, but the
   contract we quote stakeholders says "<=2 point drop under fallback." Back-feed:
   update the quality SLO for degraded-mode mode or add retrieval-reweighting on
   fallback.

3. **Cost 1.6x during chaos** (severity: info, owner: none). Inside budget. Document.
   Back-feed: confirm the 3x cost threshold in the charter is still correct.

4. **Scribe cadence was a struggle** (severity: process, owner: chaos team). Ada noted
   that the first five minutes of chaos had too many signals to timestamp manually.
   Back-feed: Grafana "gameday mode" dashboard with pinned panels and a one-key
   screenshot shortcut, then replace freeform scribe notes with that export.
```

The specific findings above are illustrative. The important shape is: each finding has an owner, severity, and a **back-feed** target. A gameday without back-feed is theater.

### 2.3 Continuous-practice operating model

```markdown
# chatcat Chaos Program — Operating Model (v1)

## Cadence
- **Daily (automated)**: v1 shadow suite (five experiments from exercise 01) runs at
  02:00 against the shadow cell. Grafana export posted to #chaos-reports. Red = page
  the chaos team; green = no action.
- **Weekly (automated)**: single-experiment chaos-friday run on the 1% prod cell at
  15:00 local Friday. Rotates through the portfolio. On-call shadow is required.
- **Quarterly (live gameday)**: one 2-hour live gameday per quarter with full roles.
  Target rotates: Q1 provider, Q2 compute, Q3 retrieval, Q4 integrated.

## Backlog
Chaos experiments live in a backlog alongside features. Entry criteria:
- Must map to a failure surface (provider, compute, retrieval, output, cache).
- Must reference either a real incident (with ticket) or a framework control
  (NIST AI RMF subcategory, OWASP ML Top 10 risk, or MITRE ATLAS technique).
- Must have a named owner.

Exit criteria for promotion from shadow -> prod-cell -> gameday:
- Shadow-stable for 2 consecutive weeks.
- Abort conditions machine-checked and tested once.
- Runbook link present. If no runbook exists, the experiment produces one as its first
  gameday finding before promotion is allowed.

## Back-feed
Every finding maps to exactly one of the following downstream artifacts; untagged
findings do not count.
- **Runbook** — update an existing runbook (mod-108) with the new symptom + mitigation.
- **SLO** — a new or revised SLO threshold; if a finding breaches a threshold, the
  threshold was wrong or the system was wrong. Decide which.
- **Alert** — a new alert rule, with severity and runbook link.
- **Fixture / canary** — a new canary prompt or regression fixture (mod-108 exercise 05
  back-feed discipline).
- **Chaos manifest** — the experiment itself grows a new abort probe or a new mode.
- **Doc** — a design-doc change; explicitly used sparingly, only when no runnable
  artifact applies.

## Metrics for the program itself
- Shadow suite pass rate (daily green days / 30 days). Target: > 90%.
- Mean time from finding to back-feed artifact merged. Target: < 2 weeks.
- % of findings with a back-feed artifact. Target: 100%; findings without one are a
  program smell.
- Gameday attendance diversity (SRE, ML, security, product). Target: at least 3 of
  these 4 at every quarterly gameday.
- Incidents that match a chaos experiment hypothesis. Numerator in a "value" metric:
  "the program predicted this incident class before it happened in prod."

## Quarterly report (one page, to leadership)
- Section 1: experiments run this quarter (table, 5-10 rows).
- Section 2: findings, with back-feed status (merged / in-progress / dropped).
- Section 3: incidents this quarter that match a chaos hypothesis (hits + misses).
- Section 4: next-quarter plan + the one backlog item that still needs funding.
- No charts of experiment count. Count is not a value signal; findings are.
```

### 2.4 How this maps to frameworks

- **Principles of Chaos: automate continuously** — the daily shadow + weekly 1%-prod + quarterly live is the concrete form of this principle for an AI fleet.
- **Principles of Chaos: minimize blast radius** — the promotion ladder (shadow → 1% prod → gameday) is the institutional form of the principle.
- **NIST AI RMF GOVERN 1.4** — continuous improvement is the back-feed discipline.
- **NIST AI RMF MANAGE 4.3** — periodic review processes; the quarterly report is the record.
- **OWASP ML Top 10** — the backlog uses it as a checklist; "has the fleet rehearsed detection for ML02 / ML03 / ML10 this quarter?" is a quarterly question.

### 2.5 How the rubric applies to a submission

The learner's deliverable is a gameday shape + one filled worked example + an operating model. The rubric below scores structural completeness, not stylistic polish. A learner who writes a vivid but unstructured gameday narrative with no back-feed column is below passing; a learner who writes a dry table with every column filled and every finding tagged is well above passing.

## 3. Validation steps

1. **Dry-run the shape with a trivial experiment.** Apply the pod-kill from exercise 02 and run through the 2-hour template to the letter. If the shape takes > 2:30, cut; if < 1:30, you skipped something.
2. **Check role independence.** IC and Experimenter are different humans. Scribe and Observer can be the same person in a pinch, but not IC and anyone else.
3. **Verify back-feed.** For the worked example, open the three tracker tickets or PRs that the gameday produced. If "back-feed in progress" is still the status a week later, the program is drifting.
4. **Re-run against a prior finding.** Six weeks after a finding is merged into a runbook, run the exact same chaos experiment. If the finding does not reappear, the back-feed worked; if it does, the fix was theater.
5. **Attendance check.** Walk the quarterly gameday roster; if the same three people ran all four gamedays, the program has a bus-factor problem.
6. **Pre-read discipline.** A gameday that starts without the pre-read read is uncontrolled; IC should abort and reschedule rather than run on improvised understanding.
7. **Communication drill.** In the chaos-friday 1% prod run, confirm the pre- and post-run Slack messages fired. Teams that skip this turn a chaos run into a "who broke prod" incident.
8. **No-chaos-during-paging rule check.** Sample three chaos-run timestamps and cross-check against the paging timeline; no chaos experiment should overlap with a real page.

## 4. Rubric

| Criterion                                                                           | Pass bar | Weight |
|-------------------------------------------------------------------------------------|---------|--------|
| Gameday shape has role assignments with IC independence                              | yes/no  | 2      |
| Agenda has baseline + chaos + recovery + hot-wash + findings phases                  | yes/no  | 2      |
| Pre-read includes hypothesis, manifest, aborts, rollback, comms                      | yes/no  | 2      |
| Findings template includes owner + severity + back-feed target                       | yes/no  | 3      |
| Quality findings treated as first-class, not relegated to "future work"              | yes/no  | 2      |
| Cadence has daily/weekly/quarterly tiers with distinct blast radii                   | yes/no  | 2      |
| Backlog has entry + exit criteria, including framework mapping                       | yes/no  | 2      |
| Back-feed taxonomy enumerated (runbook, SLO, alert, fixture, manifest, doc)          | yes/no  | 2      |
| Metrics measure findings and back-feed, not experiment count                         | yes/no  | 1      |
| Quarterly report is one page and includes hits/misses vs real incidents              | yes/no  | 2      |

Pass bar: >= 15 / 20 and no 0 on any weighted-2-or-more category.

## 5. Common mistakes

- **No IC independence.** Author runs the experiment, calls the aborts, and scribes. Nothing useful comes from this; it is self-reporting with extra steps.
- **Scheduling chaos during an incident.** The rule "no chaos while anything is paging" is absolute. A gameday during a live page is a self-inflicted compounding incident.
- **No pre-read.** Teams show up, apply the manifest, and figure out abort conditions in real time. This is how one of the most expensive public incidents of the chaos-engineering era happened. Pre-read is non-negotiable.
- **No back-feed.** Gameday produces findings; findings never become artifacts. Program dies in six months. Fix: every finding has a back-feed-target column and a tracker link before the room empties.
- **Metrics on experiment count.** A team runs 400 experiments in a quarter and finds nothing new. Experiment count is an activity metric, not a value metric. Measure findings merged into artifacts.
- **No quality observers.** Gamedays run by SREs only miss the groundedness / UI-marker class of findings — the AI-specific ones. Model-platform or ML-eng must attend.
- **Hot-wash skipped.** Experimenter and IC need the 20 minutes before everyone leaves. The scribe's timestamped notes become the artifact, but the hot-wash is where the surprising-but-not-breached observations get flagged. Those are usually the best findings.
- **Prod gameday with no comms.** Even a 1%-cell chaos-friday needs a #ai-oncall post at T-10m and T+2:00. Otherwise, the SRE on call for an unrelated issue reads the symptoms wrong.
- **Treating the quarterly report as PR.** The report is for the people deciding whether to fund the program. Hits vs misses against real incidents is the single most important section; if you don't have that section, you don't have a leadership narrative.
- **Promoting stage-skip.** A new experiment goes from manifest-in-repo straight to gameday without a shadow run. If the shadow run finds a bug in the manifest, the gameday burns an hour on manifest debugging instead of on chaos. Always promote in order.

## 6. References

- Principles of Chaos Engineering — https://principlesofchaos.org/
- NIST AI Risk Management Framework 1.0 — https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook — https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- Chaos Mesh Workflow / StatusCheck — https://chaos-mesh.org/docs/create-chaos-mesh-workflow/
- LitmusChaos workflows — https://docs.litmuschaos.io/docs/concepts/chaos-workflow
- Google SRE Workbook, chapter on Postmortems (back-feed discipline parallel) — https://sre.google/workbook/postmortem-culture/
