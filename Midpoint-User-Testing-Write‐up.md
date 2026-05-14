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
 
**The AI classification is what builds trust.** This was the most useful single finding from the session. When asked what gave them the most confidence the report was real, one tester said: *"The second I identified it, I knew that there was something."* A second tester elaborated: *"What I really liked was that it was able to identify the municipality of Palo Alto. That was great. Or the type of damage as well."* The classification step, not the confirmation screen, is the moment where users decide the system is legit. This validates the multi-LLM investment.
 
**The value proposition landed.** Both survey responses (Probably and Definitely on "would you use Nexa for a real civic issue?", recommend scores 4 and 5 corroborated the live behavior.
 
### Surprises
 
**Image upload failed for one of three testers.** During the session, one tester said *"so I sent the [image]..."* . This is a real bug on the critical path.
 
**Users want post-submission state, not just submission.** The single most consistent piece of feedback from the session was that the dashboard feels incomplete because users can only delete reports, not inspect them. One tester said: *"I might want to be able to click on the report I made instead of just being able to delete it, to see what picture I put up, evidence... maybe some sort of a timeline of the report being committed and now it's going to be looked at."* When asked the closing "if you could change one thing before launch, what should it be" question, the same tester answered without hesitation: *"Adding the timeline would be good. That's the obvious next step. I've submitted something but I'm not likely to stay engaged if I don't know what happens to my reports.."* This was originally scoped out of midpoint testing as a future feature; the user research is telling us it is closer to a launch blocker for retention.
 
**Spontaneous feature requests revealed a different mental model.** Testers asked for things we hadn't planned: a map of submitted issues, aggregate stats (*"which city has the most issues"*), a status timeline. They are imagining Nexa as a civic awareness platform, not just a report-submission tool. 
 
**Entry-path preference for return users.** During the A/B test, one tester articulated: *"I would want to see the dashboard first, unless I have already used it before."* The implication is that the home route should be auth-state-aware: `/` for anonymous visitors, `/dashboard` (or a hybrid view) for logged-in users.
 
### Validations
 
**Goal C (value) cleared.** Both survey responses positive (Probably plus Definitely, recommend scores 4 and 5). Testers reinforced this by asking forward-looking questions about features rather than skeptical ones about whether the product works.
 
**Goal B (workflow clarity) held.** None of the three testers backtracked more than once during their submission, and all three could narrate what they had done when asked, meeting the walkthrough-coherence portion of Hypothesis B1. Both survey respondents wrote positive open-text feedback (*"Was easy to follow,"* no requested changes). We also have live capture of all their actions recorded on our data collection platform.
 
---
 
## 4) Data Commentary
 
### Completion (Goal A)
 
In the session, 2 of 3 testers (67%) completed an image submission without help; the third hit the image upload failure. The text-only path that was tried subsequently worked, but the first attempt was the relevant measurement for Goal A.
 
### Ease and recommendation (Goals B and C)
 
Two survey responses, both from testers who completed the flow:
 
| Response | Ease (1 to 5) | Would use | Recommend (1 to 5) |
|---|---|---|---|
| Tester 1 (12:50) | 5 | Probably | 5 |
| Tester 2 (13:02) | 4 | Definitely | 4 |
 
Mean ease 4.5, mean recommend 4.5. **Hypothesis C1 met.**
 
The walkthrough-coherence portion of B1 is supported by the live session: 3 of 3 testers narrated their flow easily when asked. **Hypothesis B1 met.**
 
### Performance and resilience (Goal D)
 
The session surfaced one tester who could not complete their image submission. Otherwise everything else performed well.
 
### New features (Goal E)
 
From the in-person session (n=3):
 
- **Autocomplete:** 3 of 3 located and used without help. Pass.
- **Location detect:** 3 of 3 used successfully. Pass.
- **Dashboard:** 3 of 3 found it. Pass on discoverability, but all three wanted more than the current view offers (see "users want post-submission state" above).
- **Delete:** Used but flagged as the *wrong* primary action. Testers want detail and inspect first, delete second.
- **City form "Where to submit" card:** not explicitly discussed by testers. 

Hypothesis E1 is **partially met**: features are discoverable but the dashboard's information architecture inverts user priority (delete is prominent, inspect and timeline are absent).
 
### Current process frustration (context)
 
Survey respondents rated frustration with the *current* civic reporting process at 2 and 3 (mean 2.5). One had reported before via email, one had not reported at all. This is consistent with the broader external research that most people who notice civic issues don't report them, suggesting Nexa is reaching the right audience.
 
### A/B test 1: Entry path
 
Run live during the session. One tester articulated what we suspect is the right model for return users: *"I would want to see the dashboard first, unless I have already used it before."* However, another tester disagreed, and the third didn't prefer one over the other.
 
### A/B test 2: Assistance level
 
No one needed any hints or got stuck.
 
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
 
**P0:**
 
1. **Fix image upload.** Reproduce from the recording, patch, and add a smoke test. This single bug is the cause of missing Goal A.
2. **Add a recoverable error path on image upload failure.** Even after the bug is fixed, the right user experience on any future failure is "try again, switch to text-only, or contact support," .
**P1, launch blockers per user research:**
 
3. **Add a report-detail view to the dashboard.** Tap on a report to see the photo, classification, status, and a placeholder timeline. This was the most-requested feature in the session, framed by one tester as the literal answer to "what would you change before launch." 
4. **Add at least a placeholder status timeline** ("Submitted, Acknowledged, In progress, Resolved"). Even if real agency dispatch isn't wired up, surfacing the lifecycle closes the trust gap that emerged in the debrief. 

### What we did well
 
- **Real-world deployment, not localhost.** Testing the live Vercel build surfaced the image upload bug that might not have reproduced in dev.
- **Two evidence streams from the same session.** Watching testers in the room gave us behavior (the AI classification trust finding, the timeline request, the entry-path preference). The two surveys gave us a structured rating cross-check that confirmed the qualitative direction.
- **Pre-committed decision rules.** Because each hypothesis had a threshold and an action attached, the image upload bug mechanically becomes a P0; we didn't have to re-litigate priority after the fact.
- **Live debrief got us the most important finding.** The "if you could change one thing before launch" question is the one that surfaced the timeline and report-detail request. We would not have gotten that depth from a survey alone.
- **Live action Capture.** We capture all live events on the app, so we have recordings of how users navigated.

### What we will do differently next time
 
- **Get a survey response from every demo tester.** Two of three completed the survey; the third (the one who hit the bug) didn't. We are missing the rating from a data point.
- **Add a hypothesis for retention intent, not just first-use intent.** The "would you use this?" question is about trying Nexa; the timeline finding is about coming back. These are different. Future surveys should ask: "After submitting, would you check back to see what happened?"

### What we learned
 
1. **The core product hypothesis is validated.** Workflow completion when the build works (2 of 3, both surveys positive), spontaneous feature requests from live testers, and explicit "Definitely would use" responses say the product works.
2. **AI classification is the trust moment.** Users decide Nexa is real when the system identifies the municipality and the damage type, not at the confirmation screen. 
3. **Submission is not the end of the workflow in users' minds.** Users want post-submission visibility (status, timeline, history with detail). We scoped this out of midpoint testing as a future feature.

### How we will use those insights
We plan to implement the P0 and P1 requirements that we scoped out as a result of our findings. For our next testing session, we will also focus more on retention intent and dashboard questioning.
 