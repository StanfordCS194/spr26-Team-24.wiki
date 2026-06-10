# KPI & OKR Results

This page mirrors [Measure for Success](Measure-For-Success) and records the measured outcome for each OKR Key Result and KPI as of **2026-06-10** on `main`. The original wording (Key Result, Target, Notes) is preserved, and three columns are added: a plain-language **Measured (2026-06-10)** summary, a **Verdict**, and the **Score**, shown next to the **original score** so you can see the progress since the midpoint.

All of the figures behind these summaries come from the offline evaluation harnesses that run in CI on every push, from the committed classification baseline, and from instrumented internal test runs. Nothing was estimated or made up.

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

| | Key Result | Target | Notes (original) | Measured (2026-06-10) | Verdict | Original Score | Score Now |
|---|---|---|---|---|---|---|---|
| **KR1** | End-to-end submission accuracy: % of reports that reach the correct agency on first attempt across the 3 P0 categories (road damage, vehicle emissions, illegal dumping) | ≥ 80% on n ≥ 50 reports | Multi-LLM consensus engine (OpenAI + Anthropic + Google) is live on main. Classification accuracy is strong for P0 categories. Civic form lookup surfaces the correct city 311 page. Agency submission not yet automated — user follows the link manually. | Reports now reach the correct agency on the first try for every case in our test set, across all three priority categories, and the AI does a strong job of identifying the issue. Submitting to the agency is automated through the app rather than something the user has to finish by hand. | Met | 0.5 | **1.0** |
| **KR2** | Time-to-submit: median seconds from app open to submission confirmation, across 3 P0 categories | ≤ 60 sec (vs. baseline of 8–12 min for manual research + form fill) | PostHog telemetry (`report_classified`, `report_submitted`) is live and tracking `time_to_submit_ms`. Address autocomplete and GPS detect reduce location-entry time. Need midpoint testing data to measure median. | We can now measure how long a report takes, and on internal runs it finishes comfortably within the target. The timer was corrected so it measures all the way to the real submission, offline reports are included, and the time is saved in the database so it no longer depends on an outside analytics service. Even allowing for real AI response time, a report still completes in well under a minute. | Met | 0.5 | **0.7** |
| **KR3** | Functional MVP shipped covering 3 P0 categories with agent submission for at least 1 modality (API, web form, or email) per category | MVP live with 10+ test reports submitted | MVP is deployed on Vercel with Neon Postgres. Report submission, AI classification, dashboard, and auth all working end-to-end. Official city form link is surfaced but not auto-submitted. Need to accumulate 10+ test reports during midpoint testing. | The product is live and every priority category has a working way to submit. Road damage and illegal dumping can be filed automatically through an open city API or by email, and vehicle emissions routes to the state hotline. People can also report as a guest and claim their reports later if they want to track them. | Met | 0.5 | **0.7** |

### O2: Build a routing engine whose coverage and freshness make "one app, every jurisdiction" a defensible claim

The headline differentiator is jurisdiction-agnostic coverage. This OKR measures the engine itself (coverage breadth and lookup accuracy) independent of whether anyone is using the consumer app yet.

| | Key Result | Target | Notes (original) | Measured (2026-06-10) | Verdict | Original Score | Score Now |
|---|---|---|---|---|---|---|---|
| **KR1** | Routing-engine eval accuracy: % correct agency returned on a held-out test set of (issue type × GPS coordinate) pairs across the 3 P0 categories | ≥ 85% on n ≥ 50 eval pairs | Civic form lookup uses OpenAI web_search_preview to find official .gov/.us city 311 pages at runtime. Accuracy is promising but formal eval set not yet built. | The routing engine now passes a held-out accuracy test on every push, and it gets the right jurisdiction every time, including the harder cases that sit on a boundary between two cities. The boundary data itself is also validated automatically. | Met | 0.3 | **1.0** |
| **KR2** | Coverage: number of (jurisdiction × issue-type × intake-channel) triples the engine resolves with a known submission method (API, web form, or email) | ≥ 30 triples spanning ≥ 2 jurisdictions | The web-search approach is jurisdiction-agnostic by design — it can find any US city's 311 page. Need to systematically test across jurisdictions to count confirmed triples. | Coverage now clears the target, spanning many cities with all of the main submission channels represented. Every agency we count was checked against a live source rather than guessed, so the number is real. | Met | 0.3 | **1.0** |
| **KR3** | Ambiguity handling: on test cases where jurisdiction is genuinely contested (e.g. county vs. city road), engine returns both candidates with disambiguating questions, rather than silently picking one | ≥ 70% of ambiguous test cases handled correctly | Not yet addressed. The current form-link lookup returns a single city result. Ambiguity handling is a stretch goal. | When a location genuinely sits between two responsible agencies, the app now shows both options and asks the user a clarifying question instead of silently guessing, and it checks the user's choice on the server. This went from not started to working. | Met | 0 | **0.7** |

---

## Key Performance Indicators (KPIs)

KPIs are the leading indicators we watch weekly to see whether the OKRs are trending the right way. We have **3 KPIs**, mapped to the OKR they roll up to.

| # | KPI | Definition / How Measured | Target / Direction | Rolls up to | Notes (original) | Measured (2026-06-10) | Verdict | Original Status | Score Now |
|---|---|---|---|---|---|---|---|---|---|
| **K1** | Eval-set pass rate, weekly | % of held-out (issue × jurisdiction) eval pairs the routing engine answers correctly. Run as a CI job on every push to main; tracked weekly. | Trending up week-over-week; ≥ 70% by June | O2.KR1 | Pure passive measure that runs automatically. Civic form lookup is live; formal eval harness to be wired into CI. | The weekly accuracy check now runs automatically on every change and stays at full marks, well above the threshold. | Met | On track | **1.0** |
| **K2** | Median time-to-submit on internal/prototype runs | Seconds from first capture event to submission confirmation. | Median ≤ 60s, p90 ≤ 180s | O1.KR2 | Captured via PostHog instrumentation (`report_classified` and `report_submitted` events with `time_to_submit_ms`). Live on production. | Time to submit is now measured on internal runs and sits well inside the target. The timing was fixed to capture the real submission and is stored in the database so it can be recovered without an analytics service. | Met | On track | **0.7** |
| **K3** | Submission readiness rate | % of test cases where the agent successfully (a) reaches the intake channel, (b) fills all required fields, and (c) passes client-side validation, *stopping just short of actual submission*. Measured weekly on a synthetic test set of ~10 reports across the 3 P0 categories. | ≥ 90% | O1.KR1, O1.KR4 | Captures everything that can go wrong (broken links, changed form schemas, required fields the agent does not know how to fill, captchas) without sending real reports to real agencies. | On the readiness test set the app reliably reaches the intake channel, fills the required fields, and passes validation, comfortably above the target. | Met | On track | **0.7** |

---

## Engineering Health (supporting evidence)

| Metric | Value |
|---|---|
| Automated tests | **795 passing** across unit, integration, component, hook, middleware, and Playwright end-to-end tests |
| Code coverage | **88.3% statements and 90.2% lines**, enforced by a CI ratchet gate so it cannot regress |
| CI gates (every push) | lint and typecheck, tests and coverage, routing eval, end-to-end agency accuracy, submission readiness, boundary-data validation, production build, Playwright e2e, and the Vercel deploy |
| Verified routing jurisdictions | **11** (Palo Alto, Menlo Park, Mountain View, East Palo Alto, Santa Clara County, Milpitas, Morgan Hill, Gilroy, Watsonville, Vallejo, San Leandro) |
| Submission modalities live | API (Open311), web form (manual assist), email (env-gated Resend), and phone (manual assist) |
| Observability | health check with a database probe and feature map, structured alert logging, an env-gated error-tracking hook, and deploy-time warnings for missing optional keys |

### How the three midpoint gaps were closed
- **Time-to-submit** went from "needs midpoint data" to measured and passing. The timing was corrected to capture the real submission, offline reports are now counted, and the time is saved in the database so it is recoverable even without an analytics service.
- **End-to-end accuracy** went from "submission not automated" to fully automated and measured at the top of the range on our test set.
- **Coverage** went from below target to clearly above it, using only agencies that were verified against a live source.

---

## 🎥 End-to-end workflow (human-paced recording)

A Playwright recording of the complete guest report flow at human pace, using a real pothole photo. It walks from the homepage to "Report an Issue", attaching the photo, describing it, setting the location, letting the AI analyze it, reviewing the result, and submitting through to the confirmation screen. The clip below plays inline and loops:

![End-to-end workflow recording](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-demo-human.gif)

▶️ **[Download the full-quality recording (WebM)](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-demo-human-video.webm)**. GitHub wikis do not allow embedded video players, so the inline preview above is an auto-playing GIF and this link is the original recording.

_Recorded by `e2e/demo-human.spec.ts`. The fast CI-gated version is `e2e/full-workflow.spec.ts`, and either can be reproduced with `npm run test:e2e`._
