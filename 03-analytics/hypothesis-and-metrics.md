# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |


# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** The Fleet Coordinator
- **Goal , what this user is ultimately trying to achieve:** Coordinate fleet operations quickly and accurately through a single, reliable and intuitive platform, without unnecessary administrative effort or external workarounds.
- **Friction / moment of misery , the specific pain blocking their goal:** When the dispatcher reassigns a route, the updated instructions take 8–15 minutes to reach the driver, who may already be travelling in the wrong direction. Combined with outdated delivery statuses and unnecessary product complexity, this forces the dispatcher to rely on WhatsApp for real-time coordination rather than RouteLogic.
- **Current workaround , the external tool or manual process they rely on (M2):** Due to delayed route reassignments and unreliable delivery status updates, the fleet dispatcher uses WhatsApp as an alternative real-time coordination system, while RouteLogic becomes a secondary administrative system.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must solve the growing risk of customer churn, revenue loss and declining market competitiveness by addressing the unnecessary product complexity that slows frontline fleet coordinators in performing their everyday operational tasks.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For frontline fleet coordinators, we will deliver a simplified, intuitive and faster operational experience through RouteLogic Velocity, while preserving advanced enterprise capabilities, because declining user adoption and the growing threat of leaner competitors demand immediate action to restore customer confidence, protect revenue and regain competitive advantage.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes to both the questions
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Yes, the workflow data reinforces our identified workaround by demonstrating why fleet dispatchers may move operational activities outside RouteLogic. Route assignment takes 8.2 minutes compared to a 4-minute benchmark, while compliance checks take nearly five times longer than the benchmark. Workflow completion drops from 71% at route assignment to 48% at compliance checks, 31% at shift handoff and just 18% at daily reporting.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The most relevant CSAT cell for my Fleet Dispatcher persona is Coordinators × Core Dispatch (4.1/5). Although satisfaction is relatively high, our earlier research reveals specific friction within this capability, particularly delayed route reassignments and outdated delivery statuses, which are not visible in the aggregated CSAT score.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system.” — UXR-02
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Route assignment takes 8.2 minutes against a 4-minute benchmark. Daily time lost to manual workarounds has increased from 9 to 31 minutes. Coordinator NPS has declined from +18 to −12, while the Velocity pilot demonstrated a 34% improvement in route reassignment speed.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** The Fleet Dispatcher/ Coordinator, whose goal is to coordinate fleet operations quickly and accurately through a single, reliable platform, but who relies on WhatsApp due to delayed route reassignments and unreliable operational visibility.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Remove unnecessary complexity and synchronisation delays that prevent fleet dispatchers from executing time-critical operational tasks without external tools and manual intervention.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Fleet dispatchers shift their everyday coordination activities from WhatsApp back to RouteLogic, increasing frontline adoption, restoring product trust, improving customer retention and protecting revenue.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Reduce average end-to-end route reassignment time, measured from the dispatcher initiating a reassignment to the driver receiving and acknowledging the updated instructions.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Maintain manager CSAT for the Financial Reporting Suite at or above its current baseline of 4.5/5, ensuring frontline simplification does not compromise existing enterprise value.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Conduct a 6-week pilot across at least three representative fleet accounts, capturing a minimum of 300 route reassignment events and comparing performance against a pre-pilot baseline.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on dispatcher interviews confirming reliance on WhatsApp due to 8–15-minute route synchronisation delays, route assignment taking 8.2 minutes against a 4-minute benchmark, and 31 minutes lost daily to manual workarounds, I believe that simplifying core dispatch workflows and enabling reliable, real-time synchronisation for Fleet Dispatchers will result in increased frontline adoption, reduced dependency on external tools and improved customer retention, as measured by a 30% reduction in average end-to-end route reassignment time.

