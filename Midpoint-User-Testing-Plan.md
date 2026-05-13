# Midpoint User Testing Plan - Nexa

## 1) Purpose

This plan defines how we will run midpoint user testing for **Nexa** and how we will convert feedback into actionable product work.

Primary question: **Can a first-time user successfully understand Nexa, authenticate, and submit a civic issue report with confidence?**

Secondary question: **Do users perceive clear value after submission, or do they expect features not yet implemented (tracking/history/agency follow-through)?**

---

## 2) Build Snapshot (What Is Testable Right Now)

Based on the current codebase, we should test the flows that are implemented:

- Landing page at `/`
- Register and login at `/register` and `/login`
- Session state in navbar (`/api/auth/me`)
- Report wizard at `/report`:
  - Describe issue (text and/or image)
  - Optional geolocation + reverse geocoding
  - AI classification step (`/api/reports/classify`)
  - Final submit (`/api/reports`)
  - Confirmation view

### Out of scope for midpoint testing (not currently implemented end-to-end)

- Dashboard/history views for submitted reports
- Profile management/settings
- Admin/moderation tools
- Real agency dispatch/integration lifecycle

If testers ask for these, capture as feedback. We will not treat their absence as a bug unless we already thought we had implemented the feature.

---

## 3) Testing Goals and Hypotheses 

### Goal A - Basic required functionality

- Verify users can complete register/login/logout.
- Verify users can submit a report using:
  - text only
  - image only
  - text + image

**Hypothesis A1:** At least 80% of testers complete one report submission without facilitator help.

### Goal B - UX clarity (

- Validate if users understand the 3-step report flow.
- Identify where users hesitate or backtrack.

**Hypothesis B1:** Most users can describe what happens after submission in their own words.

### Goal C - Core value proposition

- Validate if users feel "this would be useful in real life" after seeing confirmation.

**Hypothesis C1:** Users rate value >= 4/5 when asked: "Would you use this to report a local issue?"

### Goal D - Performance and resilience

- Check responsiveness during real usage (especially image upload/classification).
- Check behavior with denied geolocation and poor network.

**Hypothesis D1:** Classification + submit feedback remains understandable even if API errors occur.

---

## 4) Session Logistics

- **Test duration per user:** 8-10 minutes
- **Target testers:** 5-8 external users (non-team members)
- **Facilitator roles:**
  - Facilitator: introduces tasks, keeps time, intervenes only when needed
  - Recorder: logs observations and creates GitHub issues live
  - Surveyor: provides the Google Form feedback form and verifies it has been filled out
- **Midpoint setup:** keep this plan open on a nearby screen (or printed copy)

---

## 5) Environment Setup Checklist (Before Testers Arrive)

1. Start DB from repo root:
   - `docker compose up -d`
2. Start app:
   - `cd nexa`
   - `npm install` (if needed)
   - `npm run dev`
3. Confirm health:
   - open `http://localhost:3000/api/health`
4. Verify required env vars are available:
   - `DATABASE_URL`
   - `JWT_SECRET`
   - `OPENAI_API_KEY`
5. Sanity pass (team member):
   - register test user
   - login
   - submit one report end-to-end
6. Prepare fallback:
   - 2-3 sample photos ready on desktop in case tester has none

---

## 6) Facilitator Script

### Opening (30-45 sec)

"Thanks for testing Nexa. We are testing the product, not you. Please think out loud as you use the app. If something is confusing, that helps us. We may ask a few quick questions at the end."

### Intervention policy

- Let tester self-navigate first.
- If blocked for >90 seconds with no progress, offer one small hint.
- Record every intervention as a usability issue candidate.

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

---

### Task 4 - Submit image-based report (2 min)

**Prompt to tester:** "Submit another report using a photo (with or without text)."

**Observe:**
- Image upload affordance clarity
- Classification latency tolerance
- Error handling if classify fails

---

### Task 5 - Location handling and edge case (1-2 min)

**Prompt to tester:** "Try 'Detect' location. If prompted, deny location once, then proceed."

**Observe:**
- Is fallback path clear when geolocation fails?
- Do users know how to continue without exact coordinates?

---

### Task 6 - Value and trust debrief (1-2 min)

Ask 3 quick questions:

1. "What part felt most confusing?"
2. "What gave you the most confidence?"
3. "If we changed one thing before launch, what should it be?"

Rate (1-5):
- ease of use
- confidence report was actually filed
- likelihood of real-world usage

---

## 8) Lightweight A/B Tests We Can Run At Midpoint

Because this build has a single implemented flow, we will run **process A/B tests** (not code-branch A/B) during sessions:

### A/B Test 1 - Entry path

- **A:** Start user at `/` and ask them to find report flow naturally
- **B:** Start user directly at `/report`

**Learn:** Is landing-page messaging helping or adding friction?

### A/B Test 2 - Assistance level

- **A:** No hints unless blocked >90 sec
- **B:** One proactive orientation hint before Task 3

**Learn:** Is confusion due to UX itself or lack of context?

---

## 9) Feedback Capture Method (Single Source of Truth)

We will capture all actionable feedback as **GitHub Issues** during sessions.

### Required issue labels

- Type: `bug`, `usability`, `enhancement`, `performance`
- Severity: `sev/high`, `sev/medium`, `sev/low`
- Area: `auth`, `report-flow`, `ai-classify`, `location`, `copy`, `trust`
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
- [ ] App and DB running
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
