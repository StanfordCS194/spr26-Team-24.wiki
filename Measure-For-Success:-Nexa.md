# Measure For Success: Nexa
 
This document defines the OKRs and KPIs used to measure Nexa's progress through the spring quarter.
 
## Score Key
 
| Score | Meaning |
|---|---|
| 0 | Not Started |
| 0.3 | To Be Determined |
| 0.5 | On Track |
| 0.7 | Delivered |
| 1.0 | Beyond Expectations |
 
---
 
## Objectives and Key Results (OKRs)
 
We have two OKRs for the quarter. **O1** is the end-to-end product objective: does Nexa actually turn an observation into a correctly routed, submitted report. **O2** is the routing-engine objective: does the proprietary jurisdiction × issue-type mapping cover enough ground to make the "one app works everywhere" claim defensible. 
 
### O1: Prove that AI-mediated civic reporting is materially faster and more accurate than the status quo
 
This rolls up the PRD's core loop (capture → classify → confirm → submit → track) into measurable claims. We need to beat manual reporting on speed and routing accuracy.
 
| | Key Result | Target | Score | Notes |
|---|---|---|---|---|
| **KR1** | End-to-end submission accuracy: % of reports that reach the correct agency on first attempt across the 3 P0 categories (road damage, vehicle emissions, illegal dumping) | ≥ 80% on n ≥ 50 reports | 0 | Measured by manual audit of agency confirmations + spot-checks against ground-truth jurisdiction lookups. |
| **KR2** | Time-to-submit: median seconds from app open to submission confirmation, across 3 P0 categories | ≤ 60 sec (vs. baseline of 8–12 min for manual research + form fill) | 0 | Captured automatically via app instrumentation.  |
| **KR3** | Functional MVP shipped covering 3 P0 categories with agent submission for at least 1 modality (API, web form, or email) per category | MVP live with 10+ test reports submitted | 0 | "Submitted" = agency-side receipt confirmed, not just "we sent it." |
 
### O2: Build a routing engine whose coverage and freshness make "one app, every jurisdiction" a defensible claim
 
The headline differentiator is jurisdiction-agnostic coverage. This OKR measures the engine itself (coverage breadth and lookup accuracy) independent of whether anyone is using the consumer app yet. 
 
| | Key Result | Target | Score | Notes |
|---|---|---|---|---|
| **KR1** | Routing-engine eval accuracy: % correct agency returned on a held-out test set of (issue type × GPS coordinate) pairs across the 3 P0 categories | ≥ 85% on n ≥ 50 eval pairs | 0 | Held-out set built from manual lookups against authoritative .gov sources. Distinct from O1.KR1: this measures the lookup in isolation, not end-to-end. |
| **KR2** | Coverage: number of (jurisdiction × issue-type × intake-channel) triples the engine resolves with a known submission method (API, web form, or email) | ≥ 30 triples spanning ≥ 2 jurisdictions | 0 | The PRD names ≥ 30 pairs in 1–2 municipalities as the June minimum. |
| **KR3** | Ambiguity handling: on test cases where jurisdiction is genuinely contested (e.g. county vs. city road), engine returns both candidates with disambiguating questions, rather than silently picking one | ≥ 70% of ambiguous test cases handled correctly | 0 | Curated eval set of 20+ known-ambiguous cases (street-boundary potholes, multi-jurisdiction waterways, etc.). Tests engine behavior under uncertainty. |
 
---
 
## Key Performance Indicators (KPIs)
 
KPIs are the leading indicators we watch weekly to see whether the OKRs are trending the right way. We have **3 KPIs**, mapped to the OKR they roll up to. 
 
| # | KPI | Definition / How Measured | Target / Direction | Rolls up to | Notes |
|---|---|---|---|---|---|
| **K1** | Eval-set pass rate, weekly | % of held-out (issue × jurisdiction) eval pairs the routing engine answers correctly. Run as a CI job on every push to main; tracked weekly. | Trending up week-over-week; ≥ 70% by June | O2.KR1 | Pure passive measure that runs automatically.  |
| **K2** | Median time-to-submit on internal/prototype runs | Seconds from first capture event to submission confirmation. | Median ≤ 60s, p90 ≤ 180s | O1.KR2 | Captured via app instrumentation. Even with 5 internal users/week we can detect regressions.|
| **K3** | Submission readiness rate | % of test cases where the agent successfully (a) reaches the intake channel, (b) fills all required fields, and (c) passes client-side validation, *stopping just short of actual submission*. Measured weekly on a synthetic test set of ~10 reports across the 3 P0 categories. | ≥ 90% | O1.KR1, O1.KR4 | Captures everything that can go wrong (broken links, changed form schemas, required fields the agent does not know how to fill, captchas) without sending real reports to real agencies. |
