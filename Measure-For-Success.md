<html><head></head><body><h1>Measure For Success: Nexa</h1>
<p><strong>Team 24, Stanford CS194, Spring 2026</strong>
<strong>Last updated:</strong> May 2, 2026</p>
<p>This document defines the OKRs and KPIs used to measure Nexa's progress through the spring quarter..</p>
<h2>Score Key</h2>

Score | Meaning
-- | --
0 | Not Started
0.3 | To Be Determined
0.5 | On Track
0.7 | Delivered
1.0 | Beyond Expectations


<hr>
<h2>Weekly Update Protocol</h2>
<p>Each Monday before the SGM:</p>
<ol>
<li>Pull the K1–K3 numbers from the analytics dashboard (or manual log if dashboard is not yet live).</li>
<li>Update the OKR scores in the tables above using the score key.</li>
<li>Note any KR that has slipped from 0.5 → 0.3 with a one-line explanation.</li>
<li>Flag any KPI moving in the wrong direction for two consecutive weeks.</li>
</ol>
<h2>Open Questions on Measurement</h2>
<ul>
<li><strong>Eval set construction:</strong> O2.KR1 and K1 are only as good as the held-out eval set. If the set leaks into prompt engineering decisions, accuracy numbers become meaningless. Need a clear protocol for keeping the eval set frozen and using a separate dev set for tuning.</li>
<li><strong>Submission readiness ≠ delivery:</strong> K4 measures whether the agent can <em>prepare</em> a valid submission, not whether the agency actually receives and processes it. We are accepting this gap deliberately to avoid polluting real government queues during development. Real delivery confirmation should be added as a KPI only once we have (a) explicit pilot-municipality permission or (b) a sandbox endpoint, and not before.</li>
<li><strong>What if we get users anyway?</strong> If a few classmates do start submitting real reports, we will retroactively log time-to-submit from those sessions and fold them into K2. We just are not building OKRs that <em>depend</em> on it.</li>
</ul></body></html>