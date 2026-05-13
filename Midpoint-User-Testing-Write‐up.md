**Project:** Nexa (civic issue reporting app, [nexa-phi-tawny.vercel.app](https://nexa-phi-tawny.vercel.app/))
**Testing date:** May 13, 2026
**Evidence base:** In-person session with 3 testers (audio-recorded via Zoom) plus 2 post-session survey responses
**Companion document:** Midpoint User Testing Plan (Wiki)
 
---
 
## 1) Setup
 
We ran the test plan documented in the Wiki against the live Vercel build of Nexa during a single midpoint demo session on May 13. Three testers met with the team in person and worked through the task script on their own devices. We left a Zoom call running on a laptop in the room solely to capture an audio recording of the session. After completing the tasks, testers filled out the Google Form ([link](https://docs.google.com/forms/d/e/1FAIpQLSfEg7XtVFfoF8juP1c-MDLciWGzjtTLdtEZnXePVw8GAQRS0g/viewform)) on their own devices. Two of the three testers submitted survey responses.
 
The in-person session is the primary evidence source for this write-up. Being in the room let us directly observe where testers hesitated, what they spontaneously asked for, and how they responded to follow-up debrief questions. The audio recording gives us verbatim quotes after the fact. 
---
 
## 2) Goals and Expected Outcomes
 
The test plan committed to five hypotheses with decision rules attached:
 
| Goal | Hypothesis |
|---|---|
| A. Functional completion | At least 80% of testers submit a report without help |
| B. End-to-end UX clarity | At least 70% move through the flow with no more than one backtrack and give a coherent walkthrough |
| C. Perceived value | Median rating of at least 4/5 on "would you use this?" |
| D. Performance and resilience | Loading and error states remain understandable through failures |
| E. New features (autocomplete, city form link, delete) | At least 80% locate and use each without facilitator help |
 
Going in, we expected A, C, and D to clear easily and were least confident about B (multi-step workflow) and E (least internally polished features).
 
---
 
## 3) How Things Went
 
### What worked
 
**The deployment held.** Vercel and Neon Postgres stayed healthy across the session, the multi-LLM classification endpoint returned results within tolerable latency, and no tester encountered a 500 or auth failure.
 
**The landing page reads as intended.** The first tester said the homepage *"seems pretty straightforward, short taglines, kind of obvious it's a faster, easier way to report things,"* and a second tester added *"from the homepage, it reads very cleanly."* Goal A's orientation sub-task, "can they identify core purpose in under 20 seconds," was a clean pass for all three testers.
 
**Authentication was a non-event.** When asked how easy register and login were, the response was a single word: *"Very simple."* No tester flagged auth as a friction point in either the session or the survey.
 
**Location and autocomplete worked.** All three testers used the autocomplete feature on either their text or image submission, and none flagged it as confusing or hard to find. This is a clean pass for the autocomplete portion of Goal E.
 
**The AI classification is what builds trust.** This was the most useful single finding from the session. When asked what gave them the most confidence the report was real, one tester said: *"The second I identified it, I knew that there was something."* A second tester elaborated: *"What I really liked was that it was able to identify the municipality of Palo Alto. That was great. Or the type of damage as well."* The classification step, not the confirmation screen, is the moment where users decide the system is legit. This validates the multi-LLM investment and tells us where to invest further visual emphasis.
 
**The value proposition landed.** Both survey responses (Probably and Definitely on "would you use Nexa for a real civic issue?", recommend scores 4 and 5) corroborated the live behavior: testers spontaneously generated feature requests (heat maps, aggregate views, status timelines), which only happens when users have already mentally accepted the product premise.
 
### Surprises
 
**Image upload failed for one of three testers.** During the session, one tester said *"so I sent the [image]..."* and the facilitator confirmed *"two out of three were able to submit successfully."* The one tester who could not submit corroborates the same failure mode the second survey respondent captured indirectly with *"Just a minor technical error"* on the "Yes, with some difficulty" path. This is a real bug on the critical path, not a one-off.
 
**Users want post-submission state, not just submission.** The single most consistent piece of feedback from the session was that the dashboard feels incomplete because users can only delete reports, not inspect them. One tester said: *"I might want to be able to click on the report I made instead of just being able to delete it, to see what picture I put up, evidence... maybe some sort of a timeline of the report being committed and now it's going to be looked at."* When asked the closing "if you could change one thing before launch, what should it be" question, the same tester answered without hesitation: *"Adding the timeline would be good. That's the obvious next step. I've submitted something but I'm not likely to stay engaged if I don't know what happens to my reports. Then it just feels like you're being in nowhere/nothing."* This was originally scoped out of midpoint testing as a future feature; the user research is telling us it is closer to a launch blocker for retention.
 
**Spontaneous feature requests revealed a different mental model.** Testers asked for things we hadn't planned: a map of submitted issues, aggregate stats (*"which city has the most issues"*), a status timeline. They are imagining Nexa as a civic awareness platform, not just a report-submission tool. This is upside, not a problem, but it changes what "launch" means.
 
**The CTA placement question.** One tester suggested the report-issue button should not be top-right and that the homepage could *"look like a camera or something, so it looks like the immediate workflow is taking a picture."* This is a single data point but consistent with the broader theme that photo-first reporting is the dominant mental model.
 
**Entry-path preference for return users.** During the A/B test, one tester articulated: *"I would want to see the dashboard first, unless I have already used it before."* The implication is that the home route should be auth-state-aware: `/` for anonymous visitors, `/dashboard` (or a hybrid view) for logged-in users.
 
### Validations
 
**Goal C (value) cleared.** Both survey responses positive (Probably plus Definitely, recommend scores 4 and 5). Testers reinforced this by asking forward-looking questions about features rather than skeptical ones about whether the product works.
 
**Goal B (workflow clarity) held.** None of the three testers backtracked more than once during their submission, and all three could narrate what they had done when asked, meeting the walkthrough-coherence portion of Hypothesis B1. Both survey respondents wrote positive open-text feedback (*"Was easy to follow,"* no requested changes).
 
---
 
## 4) Data Commentary
 
### Completion (Goal A)
 
In the session, 2 of 3 testers (67%) completed an image submission without help; the third hit the image upload failure. The text-only path that was tried subsequently worked, but the first attempt was the relevant measurement for Goal A.
 
| Source | Outcome | Result |
|---|---|---|
| In-session image submit | 2 of 3 succeeded | 67% |
| Survey (n=2) | 1 "Yes, easily" plus 1 "Yes, with some difficulty" | 100% any completion |
 
The session and survey diverge here, and the divergence is informative: the survey respondents are the testers who got *through* the flow, while the in-room observation shows us the failure mode in real time. Counting the live session as the authoritative measure, completion is 67% on first attempt, below the 80% threshold. By the test plan's decision rule, this triggers a P0 freeze on new feature work until the image upload bug is fixed.
 
The "stuck" causes consolidated across both evidence sources:
 
- *Image upload broken* (1 tester, observed live)
- *Minor technical error during flow* (1 survey respondent's verbatim phrase, on the "with some difficulty" path)
The image upload bug is the clearest actionable item. The recording lets us reproduce it directly.
 
### Ease and recommendation (Goals B and C)
 
Two survey responses, both from testers who completed the flow:
 
| Response | Ease (1 to 5) | Would use | Recommend (1 to 5) |
|---|---|---|---|
| Tester 1 (12:50) | 5 | Probably | 5 |
| Tester 2 (13:02) | 4 | Definitely | 4 |
 
Mean ease 4.5, mean recommend 4.5. Both responses sit comfortably above the Goal C threshold of median at least 4. **Hypothesis C1 met.**
 
The walkthrough-coherence portion of B1 is supported by the live session: 3 of 3 testers narrated their flow when asked. **Hypothesis B1 met.**
 
### Performance and resilience (Goal D)
 
The session surfaced one tester who could not complete their image submission. They were able to articulate what went wrong (they tried again, also failed), so the *error feedback* is understandable, but the underlying failure is unrecoverable. By the strict reading of Hypothesis D1, the loading state is fine but the failure path is not, because there is no actionable next step for the user once upload fails. **Goal D missed** on the recovery dimension.
 
### New features (Goal E)
 
From the in-person session (n=3):
 
- **Autocomplete:** 3 of 3 located and used without help. Pass.
- **Location detect:** 3 of 3 used successfully. Pass.
- **Dashboard:** 3 of 3 found it. Pass on discoverability, but all three wanted more than the current view offers (see "users want post-submission state" above).
- **Delete:** Used but flagged as the *wrong* primary action. Testers want detail and inspect first, delete second.
- **City form "Where to submit" card:** not explicitly discussed by testers and not flagged in the survey. Either working invisibly or invisible, cannot evaluate from this session.
Hypothesis E1 is **partially met**: features are discoverable but the dashboard's information architecture inverts user priority (delete is prominent, inspect and timeline are absent).
 
### Current process frustration (context)
 
Survey respondents rated frustration with the *current* civic reporting process at 2 and 3 (mean 2.5). One had reported before via email, one had not reported at all. This is consistent with the broader external research that most people who notice civic issues don't report them, suggesting Nexa is reaching the right audience.
 
### A/B test 1: Entry path
 
Run live during the session. One tester articulated what we suspect is the right model for return users: *"I would want to see the dashboard first, unless I have already used it before."* This is a directional finding from one tester, not a verdict, but it converges with the broader theme that users want post-submission visibility.
 
### A/B test 2: Assistance level
 
Not separately captured during the session; the testers were treated as a single group with minimal hints. Carry this forward to the next testing round.
 
---
 
## 5) Conclusions and Actions
 
### Hypothesis status
 
| Goal | Hypothesis | Result | Status |
|---|---|---|---|
| A | At least 80% complete submission | 67% (2 of 3 in session) | **Missed** (image upload bug) |
| B | At least 70% coherent walkthrough | 3 of 3 in session, both survey respondents positive | **Met** |
| C | Median at least 4 on "would you use?" | Probably plus Definitely | **Met** |
| D | Loading and error remain understandable through failures | Error legible, but failure unrecoverable | **Missed** on recovery |
| E | At least 80% locate and use new features | Autocomplete and location pass; dashboard discoverable but wrong primary action | **Partially met** |
 
### Actions
 
**P0, must fix before any new feature work:**
 
1. **Fix image upload.** Reproduce from the recording, patch, and add a smoke test. This single bug is the cause of missing Goal A.
2. **Add a recoverable error path on image upload failure.** Even after the bug is fixed, the right user experience on any future failure is "try again, switch to text-only, or contact support," not a silent dead end.
**P1, launch blockers per user research:**
 
3. **Add a report-detail view to the dashboard.** Tap on a report to see the photo, classification, status, and a placeholder timeline. This was the most-requested feature in the session, framed by one tester as the literal answer to "what would you change before launch." Without it, users said they would not stay engaged.
4. **Add at least a placeholder status timeline** ("Submitted, Acknowledged, In progress, Resolved"). Even if real agency dispatch isn't wired up, surfacing the lifecycle closes the trust gap that emerged in the debrief. Pair with the city-form-link copy so users understand which stage Nexa is responsible for and which stage the city is.
**P2, directional improvements supported by partial evidence:**
 
5. **Make `/` auth-aware:** anonymous users see the marketing landing page, logged-in users see the dashboard. One tester explicitly asked for this; it converges with the dashboard-detail theme.
6. **Strengthen photo-first affordance on the landing page.** The "camera-like homepage" suggestion is one tester's framing, but consistent with the broader pattern that the AI classification of the photo is the moment users feel the value.
7. **Confirm the "Where to submit" city form card is actually being read.** Add an explicit prompt about it in the next testing round.
**Future feature requests captured (not P0/P1, but log for roadmap):**
 
- Map view of submitted or resolved issues
- Aggregate stats by city or area
- Comparison-panel toggle if the multi-LLM display proves to be more than users want
### What we did well
 
- **Real-world deployment, not localhost.** Testing the live Vercel build surfaced the image upload bug that might not have reproduced in dev.
- **Two evidence streams from the same session.** Watching testers in the room gave us behavior (the AI classification trust finding, the timeline request, the entry-path preference). The two surveys gave us a structured rating cross-check that confirmed the qualitative direction.
- **Pre-committed decision rules.** Because each hypothesis had a threshold and an action attached, the image upload bug mechanically becomes a P0; we didn't have to re-litigate priority after the fact.
- **Live debrief got us the most important finding.** The "if you could change one thing before launch" question is the one that surfaced the timeline and report-detail request. We would not have gotten that depth from a survey alone.
### What we will do differently next time
 
- **Larger demo sample.** With three testers, a single failure swings the topline by 33 percentage points. Pre-launch, we want at least 6 to 8 testers in a single demo block so individual failures don't dominate the metric.
- **Get a survey response from every demo tester.** Two of three completed the survey; the third (the one who hit the bug) didn't. We are missing the rating from the most important data point.
- **Add a hypothesis for retention intent, not just first-use intent.** The "would you use this?" question is about trying Nexa; the timeline finding is about coming back. These are different. Future surveys should ask: "After submitting, would you check back to see what happened?"
- **Instrument the app for completion telemetry.** Self-report completion is noisy. Client-side event logging on each wizard step would let us measure drop-off objectively alongside the session observation.
- **Run the assistance-level A/B test deliberately.** It got skipped. Either commit to running it or remove it from the plan.
### What we learned
 
1. **The core product hypothesis is validated.** Workflow completion when the build works (2 of 3, both surveys positive), spontaneous feature requests from live testers, and explicit "Definitely would use" responses say the product works.
2. **AI classification is the trust moment.** Users decide Nexa is real when the system identifies the municipality and the damage type, not at the confirmation screen. This argues for visual emphasis on the classification step and against any future change that backgrounds it.
3. **Submission is not the end of the workflow in users' minds.** Users want post-submission visibility (status, timeline, history with detail). We scoped this out of midpoint testing as a future feature; the research is telling us it's closer to a launch requirement.
4. **One real bug dominates a small demo.** With three testers, the image upload bug alone cost us Goal A and Goal D. Smoke tests and pre-demo sanity passes pay for themselves immediately.
We will revisit the full test plan after the P0 and P1 actions land and run a second round before launch.
 