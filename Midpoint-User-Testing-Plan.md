# Midpoint User Testing Plan - Nexa

## 1) Purpose

This plan defines how we will run midpoint user testing for **Nexa** and how we will convert feedback into actionable product work.

**Primary research question:** Can a first-time user understand what Nexa is for, authenticate, and submit a civic issue report with confidence, without facilitator help?

**Secondary research question:** Do users perceive clear value after submission, including the AI classification comparison, the official city form link, and the dashboard history? If not, what is the minimum change needed to close the expectation gap before launch?

---

## 2) Build Snapshot (What Is Testable Right Now)

Flows currently implemented and in scope for testing (deployed on Vercel, backed by Neon Postgres):

- Landing page at `/`
- Register and login at `/register` and `/login`
- Session state in navbar (`/api/auth/me`)
- Report wizard at `/report`:
  - Describe issue (text and/or image)
  - Geolocation detection + reverse geocoding
  - Address autocomplete with Google Places suggestions (Nominatim fallback)
  - Multi-LLM AI classification (`/api/reports/classify`) — three providers in parallel with consensus engine
  - Review step showing AI classification result, comparison panel (per-model latency + confidence), and official city form link
  - Final submit (`/api/reports`) — persisted to Postgres
  - Confirmation view
- Dashboard at `/dashboard`:
  - Personal report history with status pills, category labels, timestamps
  - Two-step report deletion (owner-only, server-side auth check)

### Out of scope for midpoint testing (not currently implemented end-to-end)

- Profile management/settings
- Admin/moderation tools
- Real agency dispatch/integration lifecycle (Nexa surfaces the city form link but does not post to it)

If testers ask about these features, we capture the request as signal about user expectations. We will not treat their absence as a bug unless we already believed the feature was implemented.

---

## 3) Testing Goals and Hypotheses 

Each hypothesis below is paired with a **measurement method** and a **decision rule** so results translate directly into product action.

### Goal A — Core functional completion
 
Verify users can complete the critical path: register, login, logout, and submit a report across three input modes (text only, image only, text plus image).
 
**Hypothesis A1:** At least 80% of testers complete one full report submission without facilitator intervention.
 
- *Measure:* binary completion per tester, logged by recorder.
- *Decision rule:* if completion is below 80%, new feature work pauses until it is fixed.

### Goal B — UX clarity of the end-to-end workflow
 
Validate that users understand the full report flow as a connected sequence from landing page through confirmation, and surface mismatches between the user's mental model and what the app actually does at each stage.
 
**Hypothesis B1:** At least 70% of testers move through the workflow without backtracking more than once, and can describe the overall flow in their own words at the end of the session (what they did, in what order, and what they expect to happen next).
 
- *Measure:* recorder tracks backtrack events (clicking back, restarting a step, asking "wait, where am I?").
- *Decision rule:* if fewer than 70% give a coherent walkthrough, we prioritize a structural fix.

### Goal C — Core value proposition
 
Validate that users see real-world utility after completing one submission, and assess whether the multi-LLM comparison panel adds to or subtracts from confidence.
 
**Hypothesis C1:** Median rating of at least 4 out of 5 on "Would you use this to report a local issue?"
 
- *Measure:* Likert item on the post-session Google Form.
- *Decision rule:* if median is below 4 diagnose why.

### Goal D — Performance and resilience
 
Check responsiveness and error behavior during real usage, especially around image upload and classification, denied geolocation, and poor network conditions.
 
**Hypothesis D1:** Classification and submit feedback remain understandable to the user even when API errors occur.
 
- *Measure:* recorder notes whether the tester can articulate what the app is doing (or what went wrong) during any classification or submit delay or error observed in the session.
- *Decision rule:* if any tester cannot tell whether the system is working, waiting, or failed, the loading and error copy is treated as a priority fix before the next milestone.

### Goal E — Newly added features (autocomplete, city form link, dashboard deletion)
 
Validate that recently shipped features are discoverable and intuitive: address autocomplete suggestions, the "Where to submit" city form card, and the two-step dashboard deletion flow.
 
**Hypothesis E1:** At least 80% of testers locate and use each of the three features (autocomplete, city form link, delete) without facilitator guidance.
 
- *Measure:* per-feature binary discoverability flag per tester.
- *Decision rule:* any feature that falls below 80% discoverability gets a copy or affordance fix before launch.

---

## 4) Session Logistics

- **Duration per tester:** 8–10 minutes for tasks plus 2–3 minutes for debrief.
- **Target testers:** 5-8 external users (non-team members)
- **Facilitator roles:**
  - Facilitator: introduces tasks, keeps time, intervenes only when needed
  - Recorder: logs observations and creates GitHub issues live
  - Surveyor: provides the Google Form feedback form and verifies it has been filled out
- **Bias mitigation:** the facilitator does not answer "is this right?" questions during tasks; they redirect with "what would you do next?" so we measure intuition, not coached behavior.
- **Midpoint setup:** keep this plan open on a nearby screen (or printed copy)

---

## 5) Environment Setup Checklist (Before Testers Arrive)

1. Confirm Vercel production deployment is green (or start local):
   - `cd nexa && npm run dev`
2. Confirm health:
   - open `https://<vercel-domain>/api/health` (or `http://localhost:3000/api/health`)
3. Verify required env vars are available:
   - `DATABASE_URL` (Neon Postgres)
   - `JWT_SECRET`
   - `OPENAI_API_KEY`
   - `ANTHROPIC_API_KEY`
   - `GOOGLE_API_KEY`
4. Sanity pass (team member):
   - register test user
   - login
   - submit one report end-to-end (text + photo + location)
   - verify report appears on `/dashboard`
   - verify AI comparison panel shows multiple model results
   - verify "Where to submit" card appears on review step
   - delete the test report from dashboard
5. Prepare fallback:
   - 2-3 sample photos ready on desktop in case tester has none

---

## 6) Facilitator Script

### Opening (30-45 sec)

"Thanks for testing Nexa. We are testing the product, not you, so if something is confusing that is information we need. Please think out loud as you go. I will mostly stay quiet and let you explore, and we will chat for a couple of minutes at the end."

### Intervention policy

- Let tester self-navigate first.
- If blocked for more than 90 seconds with no progress, offer one minimal hint ("try looking at the top of the page").
- Every intervention is logged as a usability issue candidate, regardless of severity.

---

## 7) Task Script for Each Tester

### Task 1 - First impression and orientation (1 min)

**Prompt to tester:** "Open the home page and tell us what you think this app does."

**Observe:**
- Can they identify core purpose in under 20 seconds?
- Do they naturally find the CTA for reporting?

---

### Task 2 - Authentication flow (2 min)

**Prompt to tester:** "Create an account, then sign out and sign back in."

**Observe:**
- Any confusion around register vs login
- Error states, form clarity, trust cues
- Whether navbar/session state is understandable

---

### Task 3 - Submit text-only report (2 min)

**Prompt to tester:** "Report a pothole using text only and complete submission."

**Observe:**
- Can they advance through steps without confusion?
- Do they understand review and confirmation screens?
- Do they trust that the report was actually captured?
- Do they notice the AI classification result and comparison panel?
- Do they notice the "Where to submit" card and city form link?

---

### Task 4 - Submit image-based report (2 min)

**Prompt to tester:** "Submit another report using a photo (with or without text)."

**Observe:**
- Image upload affordance clarity
- Classification latency tolerance
- Error handling if classify fails

---

### Task 5 - Location and autocomplete (1-2 min)

**Prompt to tester:** "Try 'Detect' location. Then clear it and type an address — do suggestions appear?"

**Observe:**
- Is GPS detect clear? Is fallback path clear when geolocation fails?
- Do autocomplete suggestions appear when typing? Is the dropdown intuitive?
- Does picking a suggestion set the GPS coordinates?

---

### Task 6 - Dashboard and deletion (1-2 min)

**Prompt to tester:** "Go to the dashboard. Can you see your reports? Try deleting one."

**Observe:**
- Can the user find the dashboard?
- Is the report history layout clear (category, status, address, timestamp)?
- Is the two-step Delete → Confirm flow discoverable and intuitive?

---

### Task 7 - Value and trust debrief (1-2 min)

Ask 3 quick questions:

1. "What part felt most confusing?"
2. "What gave you the most confidence?"
3. "If we changed one thing before launch, what should it be?"

Then three Likert items (1–5) on the Google Form: ease of use, confidence the report was filed, likelihood of real-world use.

---

## 8) Lightweight A/B Tests We Can Run At Midpoint

Because this build has a single implemented flow, we will run **process A/B tests** (not code-branch A/B) during sessions:

### A/B Test 1 - Entry path

- **A:** Start user at `/` and ask them to find report flow naturally
- **B:** Start user directly at `/report`

*Learn:* is the landing page net-helpful or adding friction before the core action?

### A/B Test 2 - Assistance level

- **A:** No hints unless blocked for more than 90 seconds.
- **B:** One proactive orientation hint before Task 3.

*Learn:* is confusion driven by the UX itself, or by missing context that onboarding could supply?

---

## 9) Feedback Capture Method (Single Source of Truth)

We will capture all actionable feedback as **GitHub Issues** during sessions.

### Required issue labels

- Type: `bug`, `usability`, `enhancement`, `performance`
- Severity: `sev/high`, `sev/medium`, `sev/low`
- Area: `auth`, `report-flow`, `ai-classify`, `location`, `autocomplete`, `dashboard`, `city-form`, `copy`, `trust`
- Source: `midpoint-testing`

### Issue title format

`[Midpoint][Area] Short problem statement`

Example: `[Midpoint][report-flow] Users unsure whether submission actually reached city agency`

### Issue body template

```md
## Context
- Tester ID:
- Session date/time:
- Device/browser:
- Task number:

## Observation
What happened?

## Expected behavior
What user expected instead?

## Evidence
- Quote from tester:
- Screenshot/video (if available):
- Repro steps:

## Impact
- Severity: High / Medium / Low
- Frequency seen: 1 user / multiple users

## Suggested next step
Potential fix or experiment.
```

---

## 10) Post-Session Grooming Workflow (Actionable Results)

Immediately after testing:

1. Merge duplicates and normalize issue titles.
2. Prioritize using this matrix:
   - **P0:** blocks core flow (register/login/report submit)
   - **P1:** major confusion/trust break
   - **P2:** quality improvements
3. Add one clear acceptance criterion to each P0/P1 issue.
4. Assign owner + target sprint.
5. Add a wiki summary table:
   - total testers
   - completion rate per task
   - top 5 issues by severity/frequency
   - key product decisions made from testing

---

## 11) Midpoint Day Checklist

- [ ] Plan is visible to testers (printout or nearby display)
- [ ] App deployed and healthy (Vercel or local)
- [ ] At least one fallback test account prepared
- [ ] Recorder assigned and issue labels ready
- [ ] Timer ready for each session
- [ ] Debrief questions ready
- [ ] Grooming pass done before submission

---

## 12) Deliverables Mapping (What We Submit)

1. **Wiki test plan** (this document, adapted to wiki format)
2. **Linked feedback evidence**:
   - GitHub issue list filtered by `midpoint-testing`
   - brief wiki summary of patterns and priorities

This directly satisfies the assignment requirement for both:
- a high-quality test plan, and
- actionable, organized results from user feedback.
