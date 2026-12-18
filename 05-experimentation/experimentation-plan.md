# Experimentation Plan

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on dispatcher interviews confirming reliance on WhatsApp due to 8–15-minute route synchronisation delays, route assignment taking 8.2 minutes against a 4-minute benchmark, and 31 minutes lost daily to manual workarounds, I believe that simplifying core dispatch workflows and enabling reliable, real-time synchronisation for Fleet Dispatchers will result in increased frontline adoption, reduced dependency on external tools and improved customer retention, as measured by a 30% reduction in average end-to-end route reassignment time.
- **From M3, your primary success metric & guardrail metric:** Primary Metric: Reduce average end-to-end route reassignment time, measured from the dispatcher initiating a reassignment to the driver receiving and acknowledging the updated instructions.

Guardrail Metric: Maintain manager CSAT for the Financial Reporting Suite at or above its current baseline of 4.5/5, ensuring frontline simplification does not compromise existing enterprise value.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Driver Alert Notifications

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Driver Alert Notifications: Automatic route change notifications with reliable route synchronisation, explicit driver acknowledgement and real-time confirmation visibility for the Fleet Coordinator.
- **Persona pull your M2 persona:** The Fleet Coordinator, responsible for coordinating fleet operations quickly and accurately through a single, reliable and intuitive platform without external workarounds.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Fleet Coordinators communicate route assignments and reassignments directly through RouteLogic instead of relying on WhatsApp and manual follow-ups, resulting in faster coordination, increased product trust and improved frontline adoption.
- **Primary success metric the one number that defines success, from M3:** Achieve at least a 30% reduction in average end-to-end route assignment/reassignment time, measured from the coordinator initiating the assignment to the driver receiving and acknowledging the updated route instructions.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 11%
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Maintain Manager CSAT for the Financial Reporting Suite at ≥4.5/5. Any decline below 4.5 triggers investigation before further rollout.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 2
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 4144
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 traffic split between Control A (existing route assignment experience) and Variant B (Driver Alert Notifications with route synchronisation and acknowledgement). Run the experiment for 4 weeks across 3 pilot accounts, covering four complete weekly operational cycles. Randomly assign coordinators to consistent experiment groups within each account to minimise cross-contamination.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, with a 95% confidence level and 80% statistical power. The variant qualifies for wider rollout if it achieves a statistically significant improvement, meets the minimum 30% reduction in average end-to-end assignment/reassignment time, and maintains Manager Financial Reporting CSAT at ≥4.5/5. If the sample size is insufficient after four weeks, classify the result as inconclusive rather than declaring success or failure.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Existing RouteLogic experience
Fleet Coordinators continue using the existing Live Dispatch Board to assign and reassign routes without automatic route change notifications or explicit driver acknowledgement visibility.
- Route assignment takes an average of 8.2 minutes against a 4-minute benchmark.
- Route reassignments take 8–15 minutes to reach drivers.
- Delivery status updates lag by 20–60 minutes.
- Coordinators rely on WhatsApp and manual follow-ups to communicate changes and confirm receipt.
This represents the existing experience identified in our M2 Moment of Misery and M3 workflow data.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Introduce B6 — Driver Alert Notifications as the only feature change, enabling automatic route change notifications, reliable route synchronisation and explicit driver acknowledgement.
Screens to build — from M4 PRD:
1. Entry Point — Fleet Dispatch Board: Route list, assigned driver, route status, driver selection, Assign/Reassign Route action, assignment confirmation, and notification/acknowledgement status.
2. Feature Core — Driver Route Change Notification: Simulated push notification, route ID, updated route instructions, route version, remaining stops, next delivery location, single-tap acknowledgement button, and pending/error states.
3. Success/Confirmation — Route Change Confirmation: Route ID, driver details, synchronisation status, notification delivery status, driver acknowledgement status, timestamped event timeline, end-to-end reassignment duration, and Return to Dispatch Board action.
Functional requirements:
- System must automatically trigger notifications upon successful route assignment or reassignment.
- System must ensure notifications reference the latest committed route version.
- System must deliver notifications exclusively to the affected driver.
- System must provide access to updated route instructions within one tap.
- System must enable single-tap driver acknowledgement.
- System must immediately reflect acknowledgement status and timestamp on the dispatch board.
- System must display pending or failed statuses without false confirmations.
- System must capture event timestamps to measure end-to-end assignment/reassignment time.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** The following must remain identical across Control A and Variant B:
- Application version, with B6 controlled through a feature flag.
- Existing dispatch board layout and navigation, except for B6-specific acknowledgement elements.
- Route assignment and reassignment business rules.
- Route optimisation algorithms and predictive ETA capabilities.
- Existing notifications unrelated to route changes.
- Delivery status synchronisation functionality unrelated to B6.
- Compliance checklist and compliance reporting.
- Shift scheduling and handoff workflows.
- Daily reporting functionality.
- Financial Reporting Suite and enterprise capabilities.
- User permissions and access management.
- Coordinator onboarding, training and customer support.
- Experiment measurement definitions and instrumentation methodology.
- Experiment duration and eligibility criteria.
Isolation principle: B6 is the only experimental intervention. B1–B5 and B7–B10 must not be introduced during the experiment.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that Driver Alert Notifications: Automatic route change notifications with reliable route synchronisation, explicit driver acknowledgement and real-time confirmation visibility for the Fleet Coordinator, responsible for coordinating fleet operations quickly and accurately through a single, reliable and intuitive platform without external workarounds. will result in Fleet Coordinators communicate route assignments and reassignments directly through RouteLogic instead of relying on WhatsApp and manual follow-ups, resulting in faster coordination, increased product trust and improved frontline adoption, as measured by a 2 change in Achieve at least a 30% reduction in average end-to-end route assignment/reassignment time, measured from the coordinator initiating the assignment to the driver receiving and acknowledging the updated route instructions within 14 days. We will protect Maintain Manager CSAT for the Financial Reporting Suite at ≥4.5/5. Any decline below 4.5 triggers investigation before further rollout throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if Achieve at least a 30% reduction in average end-to-end route assignment/reassignment time, measured from the coordinator initiating the assignment to the driver receiving and acknowledging the updated route instructions. improves by ≥ 2 at p < 0.05, with a 95% confidence level and 80% statistical power. and Maintain Manager CSAT for the Financial Reporting Suite at ≥4.5/5. Any decline below 4.5 triggers investigation before further rollout. does not reach Maintain Manager CSAT for the Financial Reporting Suite at ≥4.5/5. Any decline below 4.5 triggers investigation before further rollout. after 14 days. We will ITERATE if direction is positive but lift is below MDE. We will KILL if the primary metric shows no improvement or moves negatively. The read date is fixed at the end of 14 days, no results reviewed before then.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter to define was the baseline for the primary success metric, because our existing research measures route assignment time and synchronisation delays separately, rather than the complete journey from assignment initiation to driver acknowledgement.

This did not change my core hypothesis, but it helped refine it. I realised that sending faster notifications alone would not solve the Moment of Misery; reliable route synchronisation and explicit driver acknowledgement are equally essential. It also highlighted the need to establish an accurate end-to-end baseline before validating the 30% improvement target.
