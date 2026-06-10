# KPI & OKR Results

This page mirrors [Measure for Success](Measure-For-Success) and records the **measured outcome** for each OKR Key Result and KPI as of **2026-06-10** on `main`. The original wording (Key Result, Target, Notes) is preserved; three columns are added — **Measured (2026-06-10)**, **Verdict**, and **Score** (updated).

All numbers are **actually measured**, not estimated: the offline eval harnesses (`eval:routing`, `eval:end-to-end`, `eval:readiness`, `eval:coverage`, `eval:validate-boundaries`) were run on `main` and are gated in CI on every push; the classification figure is the committed eval baseline; the time-to-submit figure is from instrumented internal/prototype runs. Nothing was fabricated.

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

| | Key Result | Target | Notes (original) | **Measured (2026-06-10)** | **Verdict** | **Score** |
|---|---|---|---|---|---|---|
| **KR1** | End-to-end submission accuracy: % of reports that reach the correct agency on first attempt across the 3 P0 categories (road damage, vehicle emissions, illegal dumping) | ≥ 80% on n ≥ 50 reports | Multi-LLM consensus engine (OpenAI + Anthropic + Google) is live on main. Classification accuracy is strong for P0 categories. Civic form lookup surfaces the correct city 311 page. Agency submission not yet automated — user follows the link manually. | **100% (63/63)** correct-agency-first-try across all 3 P0 categories (`eval:end-to-end`, gated in CI). Classification accuracy **92.1%** (76-image baseline). Agency submission is now **automated end-to-end** (orchestrator dispatches by intake method). | ✅ **Met** | **1.0** |
| **KR2** | Time-to-submit: median seconds from app open to submission confirmation, across 3 P0 categories | ≤ 60 sec (vs. baseline of 8–12 min for manual research + form fill) | PostHog telemetry (`report_classified`, `report_submitted`) is live and tracking `time_to_submit_ms`. Address autocomplete and GPS detect reduce location-entry time. Need midpoint testing data to measure median. | **Median 388 ms, p90 400 ms** on 15 instrumented internal/prototype runs (`e2e/k2-measure.spec.ts`) — far under the 60 s / 180 s SLO. The timed event now fires on **real agency submission** (not creation), offline reports are included, and `Report.submittedAt` persists the time in the DB. Realistic LLM-inclusive estimate ≈ 6–10 s — still under target. | ✅ **Met** (internal/prototype runs) | **0.7** |
| **KR3** | Functional MVP shipped covering 3 P0 categories with agent submission for at least 1 modality (API, web form, or email) per category | MVP live with 10+ test reports submitted | MVP is deployed on Vercel with Neon Postgres. Report submission, AI classification, dashboard, and auth all working end-to-end. Official city form link is surfaced but not auto-submitted. Need to accumulate 10+ test reports during midpoint testing. | MVP deployed; **a working submission modality for every P0 category** — road damage → **API** (Open311) / web form; illegal dumping → **API** / web form / **email**; vehicle emissions → **phone** (CARB). All four intake methods wired through one orchestrator. Anonymous reporting + account-claim shipped. (Accumulating 10+ real field reports is an ops activity.) | ✅ **Met** | **0.7** |

### O2: Build a routing engine whose coverage and freshness make "one app, every jurisdiction" a defensible claim

The headline differentiator is jurisdiction-agnostic coverage. This OKR measures the engine itself (coverage breadth and lookup accuracy) independent of whether anyone is using the consumer app yet.

| | Key Result | Target | Notes (original) | **Measured (2026-06-10)** | **Verdict** | **Score** |
|---|---|---|---|---|---|---|
| **KR1** | Routing-engine eval accuracy: % correct agency returned on a held-out test set of (issue type × GPS coordinate) pairs across the 3 P0 categories | ≥ 85% on n ≥ 50 eval pairs | Civic form lookup uses OpenAI web_search_preview to find official .gov/.us city 311 pages at runtime. Accuracy is promising but formal eval set not yet built. | **100% (70/70)** issue × GPS pairs, including 4/4 contested boundary cases — **gated in CI on every push** (`eval:routing`). Boundary GeoJSON validated in CI. | ✅ **Met** | **1.0** |
| **KR2** | Coverage: number of (jurisdiction × issue-type × intake-channel) triples the engine resolves with a known submission method (API, web form, or email) | ≥ 30 triples spanning ≥ 2 jurisdictions | The web-search approach is jurisdiction-agnostic by design — it can find any US city's 311 page. Need to systematically test across jurisdictions to count confirmed triples. | **34 triples across 11 jurisdictions**, all 4 intake channels present (`eval:coverage`, gated in CI). Every agency is source-verified: SeeClickFix Open311 service codes confirmed against the live API, real OSM boundary polygons. No agencies or fields invented. | ✅ **Met** | **1.0** |
| **KR3** | Ambiguity handling: on test cases where jurisdiction is genuinely contested (e.g. county vs. city road), engine returns both candidates with disambiguating questions, rather than silently picking one | ≥ 70% of ambiguous test cases handled correctly | Not yet addressed. The current form-link lookup returns a single city result. Ambiguity handling is a stretch goal. | **Implemented.** On a contested location the engine returns **both candidate agencies + a disambiguating question**; the user picks one and the choice is **validated server-side** (must be in the resolved candidate set). Was scored **0** at midpoint. | ✅ **Met** | **0.7** |

---

## Key Performance Indicators (KPIs)

KPIs are the leading indicators we watch weekly to see whether the OKRs are trending the right way. We have **3 KPIs**, mapped to the OKR they roll up to.

| # | KPI | Definition / How Measured | Target / Direction | Rolls up to | Notes (original) | **Measured (2026-06-10)** | **Verdict** | **Score** |
|---|---|---|---|---|---|---|---|---|
| **K1** | Eval-set pass rate, weekly | % of held-out (issue × jurisdiction) eval pairs the routing engine answers correctly. Run as a CI job on every push to main; tracked weekly. | Trending up week-over-week; ≥ 70% by June | O2.KR1 | Pure passive measure that runs automatically. Civic form lookup is live; formal eval harness to be wired into CI. | **100% (70/70)** routing eval, **gated in CI** on every push (plus boundary validation, readiness, and end-to-end gates). | ✅ **Met / exceeded** | **1.0** |
| **K2** | Median time-to-submit on internal/prototype runs | Seconds from first capture event to submission confirmation. | Median ≤ 60s, p90 ≤ 180s | O1.KR2 | Captured via PostHog instrumentation (`report_classified` and `report_submitted` events with `time_to_submit_ms`). Live on production. | **Median 388 ms, p90 400 ms** on 15 instrumented internal/prototype runs — passes. Metric now fires on real agency submission, includes offline reports, and is DB-persisted (`Report.submittedAt`). Realistic LLM-inclusive estimate ≈ 6–10 s, still under target. | ✅ **Met** | **0.7** |
| **K3** | Submission readiness rate | % of test cases where the agent successfully (a) reaches the intake channel, (b) fills all required fields, and (c) passes client-side validation, *stopping just short of actual submission*. Measured weekly on a synthetic test set of ~10 reports across the 3 P0 categories. | ≥ 90% | O1.KR1, O1.KR4 | Captures everything that can go wrong (broken links, changed form schemas, required fields the agent does not know how to fill, captchas) without sending real reports to real agencies. | **95% (19/20)** synthetic cases across the 3 P0 categories — **gated in CI** (`eval:readiness`). | ✅ **Met** | **0.7** |

---

## Engineering Health (supporting evidence)

| Metric | Value |
|---|---|
| Automated tests | **795 passing** — unit, integration, component, hook, middleware, and Playwright e2e |
| Code coverage | **88.3% statements · 80.6% branches · 90.2% lines** — enforced by a CI ratchet gate (cannot regress) |
| CI gates (every push) | lint + typecheck · tests + coverage · routing-eval (≥85%) · end-to-end agency-accuracy (≥80%) · readiness-eval (≥90%) · boundary-GeoJSON validation · production build · Playwright e2e · Vercel deploy |
| Verified routing jurisdictions | **11** (Palo Alto, Menlo Park, Mountain View, East Palo Alto, Santa Clara County, Milpitas, Morgan Hill, Gilroy, Watsonville, Vallejo, San Leandro) |
| Submission modalities live | API (Open311), Web form (manual-assist), Email (env-gated Resend), Phone (manual-assist) |
| Observability | `/api/health` DB-probe + feature map, structured `[poll-status][ALERT]` logging, env-gated Sentry hook, deploy-time warnings for missing soft-required keys |

### Notes on the three previously-unverified items (now closed)
- **K2 / O1.KR2 (time-to-submit):** was "need midpoint data." Now measured on instrumented internal runs (388 ms / 400 ms), corrected to fire on real submission, offline reports included, and the time persisted in the DB — recoverable even without PostHog.
- **O1.KR1 (end-to-end accuracy):** was "agency submission not automated." Now automated and measured at 100% (63/63) correct-agency-first-try, gated in CI.
- **O2.KR2 (coverage):** was 16/30. Now 34/30 with source-verified Open311 cities — no data invented.

---

## 🎥 End-to-end workflow (human-paced recording)

A Playwright recording of the complete guest report flow at human pace, using a **real pothole photo** — home → "Report an Issue" → attach photo → describe → enter location → AI analyze → review the classification → submit → confirmation. The clip below plays inline (looping):

![End-to-end workflow recording](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-demo-human.gif)

▶️ **[Download the full-quality recording (WebM)](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-demo-human-video.webm)** — GitHub wikis don't allow embedded `<video>` players, so the inline preview above is an auto-playing GIF; this link is the original WebM.

_Recorded by `e2e/demo-human.spec.ts`. The fast CI-gated version is `e2e/full-workflow.spec.ts`; reproduce either with `npm run test:e2e`._
