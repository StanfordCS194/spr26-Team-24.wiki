# Customer Discovery Summary

---

## 1\. Target Audience & Rationale, Who is the desperate user?

Desperate user: everyday residents who notice civic issues (potholes, roadkill, broken streetlights, illegal dumping, graffiti, etc.) in their own neighborhoods and are frustrated by the current reporting channels.

We considered two alternative targets and rejected both as primary:

- Civically engaged power users (people who already report regularly), too small a population.  
- City / municipal staff on the receiving end, a real pain point, but a B2G sale with a long sales cycle that doesn't match our scope or timeline. 


The "everyday frustrated resident" is the right wedge for three reasons, all of which our survey data supports:

1. The population is large and the pain is frequent. 87% of respondents notice civic issues at least monthly; 47% notice them weekly or daily.  
2. The current process fails even motivated people. Only 4 of 15 respondents had ever actually filed a report, and 3 more explicitly said they "wanted to but didn't." That gap, between caring enough to notice and actually reporting, is exactly the gap Nexa is built to close.  
3. Baseline frustration is high but not catastrophic (mean 3.5/5). 

---

## 2\. How we became more expert on the target audience

Two streams of learning fed into our current understanding:

- Informal 1:1 user interviews with residents in our networks. These were loosely structured conversations asking people to recount the last time they noticed a civic issue, whether they reported it, and what stopped them if they didn't. The pattern that emerged repeatedly: *people don't know where to report, assume nothing will happen, or start the city website flow and abandon it.* This directly shaped the survey questions and the prototype's core flow.  
- A structured survey \+ prototype test (the data source for this synopsis), which let us move from anecdote to numbers and test whether the pain points we'd heard in interviews showed up at scale.

The combination mattered: interviews told us *why* people don't report, the survey told us *how often* and *how severely*.

---

## 3\. Volume of real-time interactions

- Survey \+ prototype test: 15 target-audience respondents (all everyday residents, non-Nexa-affiliated).  
- Informal 1:1 interviews: 11 interviewees, three graduate students.

Total target-audience touchpoints: **15 instrumented \+ 11 qualitative**.

---

## 4\. Prototypes tested and how we measured response

**Prototype:** one web prototype of the Nexa reporting flow, which users accessed on their own devices.

**How we measured response.** We captured three tiers of feedback:

| Feedback tier | What we collected | Why it matters |
| :---- | :---- | :---- |
| Objective behavioral | Whether the user completed the report start-to-finish, and where they got stuck | The most authentic signal, what people *did*, not what they said |
| Quantitative self-report | Ease-of-use (1 to 5), likelihood to use, NPS-style recommend score (1 to 5), baseline frustration with status quo (1 to 5\) | Lets us compare Nexa against the alternative and track improvement over time |
| Qualitative open-text | "Where did you get stuck?" and "What would you change?" | Surfaces the specific failure modes the numbers only hint at |

### Headline results from the prototype test (N \= 15\)

- **Task completion: 73% finished easily** (11/15 "Yes, easily"), 7% finished with difficulty, **20% got stuck** (3/15). Total completion rate is 80%.   
- **Ease of use: mean 3.7 / 5**  
- **Intent to use: 73% positive** (4 Definitely \+ 7 Probably), 27% soft (3 Maybe, 1 Unlikely). **Recommend score: mean 4.2 / 5**, the strongest metric. Users rate the *idea* higher than the current *execution*, which tells us the product is directionally right and the fixes are tactical.

### The three concrete failure modes the data surfaced

1. **Photo upload is broken for existing photos.** One user: *"It doesn't let me upload pictures I have saved on my phone, it only opens up the camera to take new ones."* This user rated ease 1/5 and was the only "Unlikely" on intent-to-use.   
2. **UI feels cluttered and unpolished.** Three separate open-text responses flagged this: *"too much information on that page,"* *"the website UI was confusing and was not intuitive,"* *"make the website seem less vibe coded."*  
3. **No feedback loop after submission.** One user (who had used the city website previously): *"not always clear that the issue was being followed up on."* This is a feature for the future as status tracking is a clear differentiator vs. the status quo.

---

## 5\. Tabular display of the data

Live source: [Nexa Survey Responses (Google Sheets)](https://docs.google.com/spreadsheets/d/1Wa4vvv7lH-Zw3hM1koHOTFuwQygOf5RwnfICncCaAVg/edit?usp=sharing)

### Per-respondent responses

| \# | Prior reporting | Frustration (1 to 5\) | Noticing frequency | Completed on Nexa | Ease (1 to 5\) | Would use Nexa | Recommend (1 to 5\) |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Wanted to but didn't | 4 | Daily | Yes, easily | 4 | Probably | 5 |
| 2 | No | 3 | Weekly | No, got stuck | 2 | Maybe | 3 |
| 3 | No | 3 | Rarely | Yes, easily | 5 | Probably | 5 |
| 4 | No | 4 | Monthly | No, got stuck | 3 | Probably | 4 |
| 5 | Yes (city website) | 3 | Weekly | Yes, easily | 3 | Probably | 3 |
| 6 | Yes (city website) | 3 | Monthly | Yes, with some difficulty | 3 | Maybe | 3 |
| 7 | No | 4 | Weekly | Yes, easily | 4 | Probably | 4 |
| 8 | No | 5 | Rarely | Yes, easily | 4 | Definitely | 5 |
| 9 | No | 4 | Monthly | Yes, easily | 3 | Maybe | 3 |
| 10 | Wanted to but didn't | 4 | Monthly | Yes, easily | 5 | Probably | 5 |
| 11 | No | 3 | Monthly | No, got stuck | 1 | Unlikely | 5 |
| 12 | No | 3 | Daily | Yes, easily | 4 | Probably | 4 |
| 13 | Yes (city website) | 4 | Daily | Yes, easily | 5 | Definitely | 5 |
| 14 | Wanted to but didn't | 3 | Weekly | Yes, easily | 5 | Definitely | 5 |
| 15 | Yes (Stanford 24hr Maintenance) | 2 | Monthly | Yes, easily | 5 | Definitely | 4 |

### Aggregate metrics

| Metric | Value | Notes |
| :---- | :---- | :---- |
| N | 15 | Target-audience respondents |
| Notice issues monthly or more often | 87% (13/15) | Problem frequency is high |
| Have ever reported | 27% (4/15) | Still a large intent-to-action gap |
| Wanted to report but didn't | 20% (3/15) | Core wedge for Nexa |
| Baseline frustration with current process | 3.5 / 5 | Annoyed but not defeated |
| Task completion on Nexa (easy or difficult) | 80% (12/15) | Up from 73% in first batch |
| Got stuck on Nexa | 20% (3/15) | Down from 27%, still too high |
| Ease of Nexa flow | 3.7 / 5 | Median 4; two outliers at 1 and 2 |
| Intent to use Nexa (Probably \+ Definitely) | 47% \+ 27% \= 73% | Definitely share grew from 9% to 27% |
| Likelihood to recommend Nexa | 4.2 / 5 | Strongest metric; concept resonates |

### Qualitative themes (coded from open-text)

| Theme | Count | Representative quote |
| :---- | :---- | :---- |
| Photo upload is broken | 1 | "It only opens up the camera to take new ones." |
| UI too cluttered / unpolished | 3 | "Too much information on that page." |
| No visibility into follow-up (status quo) | 1 | "Not always clear that the issue was being followed up on." |
| Flow is fine as-is | 1 | "Everything was straightforward." |

