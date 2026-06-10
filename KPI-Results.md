# KPI & OKR Results

_Measured against the targets defined in [Measure for Success](Measure-For-Success). Last measured: **2026-06-10** on `main`._

This page records **actual measured values**, not estimates. Numbers come from the offline eval harnesses that run in CI (routing, readiness, boundary validation, coverage) and from committed eval baselines. Where a metric requires live production data (PostHog readings, real submitted reports) and has **not** been collected yet, it is marked **Unverified** rather than guessed — no numbers were fabricated.

## 🎥 End-to-end workflow (Playwright recording)

A Playwright run of the complete guest report flow — home → "Report an Issue" → describe (text + photo + location) → AI classify → review → submit → confirmation. Recorded by `e2e/full-workflow.spec.ts` (CI-gated). The clip below plays inline (looping):

![End-to-end workflow recording](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-e2e-workflow.gif)

▶️ **[Download the full-quality recording (WebM)](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/nexa-e2e-workflow-video.webm)** — GitHub wikis don't allow embedded `<video>` players, so the inline preview above is an auto-playing GIF; this link is the original WebM.

## Score key
| Score | Meaning |
|---|---|
| 1.0 | Beyond expectations |
| 0.7 | Delivered (target met) |
| 0.5 | On track |
| 0.3 | To be determined |
| 0 | Not started |

---

## Key Performance Indicators (KPIs)

| # | KPI | Target | **Measured (2026-06-10)** | Verdict | Score |
|---|---|---|---|---|---|
| **K1** | Eval-set pass rate, weekly (CI gated) | ≥ 70% by June | **Routing eval 100% (52/52)** — gated in CI on every push; contested boundary cases 4/4. Classification eval **92.1%** (76-image set, 2026-05-22 baseline; run manually, needs VLM keys). | ✅ **Met / exceeded** | 1.0 |
| **K2** | Median time-to-submit (p90 too) | median ≤ 60 s, p90 ≤ 180 s | **Unverified.** PostHog instrumentation (`report_submitted` → `time_to_submit_ms`) is live and the read procedure is documented, but no production reading has been collected (needs the live PostHog instance + ≥10 real test reports). | ⏳ **Unverified** (instrumented) | 0.3 |
| **K3** | Submission-readiness rate | ≥ 90% | **92.9% (13/14)** synthetic cases across the 3 P0 categories — gated in CI. Reaches intake, fills required fields, passes validation, **stops short of submitting**. | ✅ **Met** | 0.7 |

---

## Objectives & Key Results (OKRs)

### O1 — Prove AI-mediated civic reporting is materially faster & more accurate than the status quo

| | Key Result | Target | **Measured (2026-06-10)** | Verdict | Score |
|---|---|---|---|---|---|
| **KR1** | End-to-end submission accuracy (correct agency, first try, 3 P0 cats) | ≥ 80% on n ≥ 50 | **Components exceed target:** classification **92.1%**, routing **100% (52/52)**, and submission is now **automated end-to-end** (orchestrator dispatches by intake method). The formal *single* end-to-end run on n ≥ 50 reports is the remaining measurement. | 🟢 **Strong / partial** | 0.7 |
| **KR2** | Median time-to-submit | ≤ 60 s | **Unverified** (same data as K2 — instrumented, not yet read). | ⏳ **Unverified** | 0.3 |
| **KR3** | MVP, 3 P0 cats, agent submission for ≥ 1 modality per category, 10+ test reports | MVP live, 10+ reports | **MVP shipped & deployed.** Working submission modality for **every** P0 category: road damage → **API** (Menlo Park Open311) / web form; illegal dumping → **API** / web form / **email**; vehicle emissions → **phone** (CARB). All four intake methods wired (API, WEB_FORM, EMAIL, PHONE). The 10+ *real* test-report count is an ops activity. | 🟢 **Mostly met** | 0.7 |

### O2 — Build a routing engine whose coverage & freshness make "one app, every jurisdiction" defensible

| | Key Result | Target | **Measured (2026-06-10)** | Verdict | Score |
|---|---|---|---|---|---|
| **KR1** | Routing-engine eval accuracy | ≥ 85% on n ≥ 50 | **100% (52/52)** issue × GPS pairs — **gated in CI on every push.** Coverage 100%, contested boundary cases 4/4. | ✅ **Met / exceeded** | 1.0 |
| **KR2** | Coverage: (jurisdiction × issue × channel) triples | ≥ 30, ≥ 2 jurisdictions | **16 triples across 5 jurisdictions**, all 4 intake channels present (API/WEB_FORM/EMAIL/PHONE). Jurisdiction breadth & channel diversity **met**; the **16/30 triple count is an honest shortfall** — reaching 30 needs more source-verified cities (no agencies/fields were invented to inflate the number). | 🟡 **Partial** | 0.5 |
| **KR3** | Ambiguity handling (return both candidates + disambiguating questions) | ≥ 70% of ambiguous cases | **Implemented.** On a contested jurisdiction the engine returns **both candidate agencies + a disambiguating question**; the user picks, and the choice is **validated server-side** (must be in the resolved candidate set). Was scored **0** at midpoint. | ✅ **Met** | 0.7 |

---

## Engineering health (supporting evidence)

| Metric | Value |
|---|---|
| Automated tests | **771 passing** (unit / integration / component / hook / middleware / e2e) |
| Code coverage | **87.7% statements · 79.6% branches · 89.5% lines** — enforced by a CI ratchet gate |
| CI gates (every push) | lint + typecheck · tests + coverage · routing-eval (≥85%) · readiness-eval (≥90%) · boundary-GeoJSON validation · production build · Playwright e2e |
| Verified routing jurisdictions | 6 (Palo Alto, Menlo Park, Mountain View, East Palo Alto, Santa Clara County, Stanford→PA) |

---

## Honest gaps (what's measured vs. what remains)

- **K2 / O1.KR2 (time-to-submit):** instrumentation and the read procedure are in place; **a production median/p90 reading from ≥10 real reports has not been taken.** This is the single biggest "unverified" item.
- **O1.KR1 (end-to-end accuracy):** every component beats target; a **single formal n ≥ 50 end-to-end measurement** would convert this from "strong" to "verified."
- **O2.KR2 (coverage):** **16 of 30** triples — a data-research task (seed more verified Open311 cities + their boundary polygons), deliberately **not** padded with invented agencies.

_Method: offline evals (`npm run eval:routing`, `eval:readiness`, `eval:coverage`, `eval:validate-boundaries`) were run on `main`; classification accuracy is the committed 2026-05-22 baseline (requires VLM API keys to re-run); time-to-submit awaits a PostHog read. See `nexa/eval/results/` and `nexa/docs/metrics/` in the repo._
