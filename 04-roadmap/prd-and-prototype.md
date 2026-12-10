# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** _(not filled in)_
- **My finalized Must-Haves (after overriding the AI):** _(not filled in)_
- **What I demoted from Must → Should/Won't, and why:** _(not filled in)_
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled in)_
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(not filled in)_
- **My shareable prototype URL:** _(not filled in)_

- # Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Fleet Coordinator

## 1. The Big Picture
- **Vision:** Empower Fleet Coordinators to communicate route changes instantly and confidently through a single, reliable operational platform without relying on WhatsApp or manual follow-ups.
- **Press release:** RouteLogic Velocity: One route change. One notification. One confirmation.

Fleet Coordinators can now assign and reassign routes directly within RouteLogic, automatically notify affected drivers and track acknowledgement from their existing dispatch board. The experience addresses the current 8–15-minute route synchronisation delays that cause drivers to follow outdated instructions and force coordinators to rely on WhatsApp for time-critical communication.

With Driver Alert Notifications, RouteLogic Velocity aims to reduce end-to-end route assignment and reassignment time by 30%, restore operational confidence and eliminate unnecessary communication overhead, while preserving the advanced enterprise capabilities that existing customers depend on.
- **Success metric:** Average end-to-end route assignment/reassignment time
- **Guardrail:** Manager Financial Reporting CSAT

## 2. The Details
### User stories
- As a Fleet Coordinator,I want affected drivers to be automatically notified when I assign or reassign a route,so that I do not need to communicate the same instructions separately through WhatsApp.
- As a Delivery Driver,I want to access and acknowledge updated route instructions directly from the notification,so that I can follow the correct route without manually contacting my coordinator.
- As a Fleet Coordinator,I want to see whether a driver has acknowledged updated route instructions,so that I can confidently continue coordinating fleet operations without manual confirmation.
### Screens to build
- 1. Entry Point — Fleet Dispatch Board: Route list, assigned driver, route status, driver selection, Assign/Reassign Route action, assignment confirmation, and notification/acknowledgement status.
- 2. Feature Core — Driver Route Change Notification: Simulated push notification, route ID, updated route instructions, route version, remaining stops, next delivery location, single-tap acknowledgement button, and pending/error states.
- 3. Success/Confirmation — Route Change Confirmation: Route ID, driver details, synchronisation status, notification delivery status, driver acknowledgement status, timestamped event timeline, end-to-end reassignment duration, and Return to Dispatch Board action.
### Functional requirements
- 1. System must automatically trigger a notification workflow for 100% of successfully confirmed route assignments and reassignments without manual intervention.
- 2. System must ensure that 100% of notifications reference the latest committed route version and provide access to the correct updated route instructions.
- 3. System must deliver notifications exclusively to the affected driver, with zero incorrect recipient assignments.
- 4. System must include the affected route identifier in each notification and provide access to updated route instructions within one tap.
- 5. System must enable drivers to acknowledge the latest route version in a single tap and record only one acknowledgement per route version.
- 6. System must immediately update the coordinator's dispatch board with the driver's acknowledgement status and corresponding timestamp upon receiving acknowledgement.
- 7. System must display an appropriate pending or failed status for 100% of unsuccessful or incomplete synchronisation and notification events, with zero false confirmations.
- 8. System must capture assignment initiation, route synchronisation, notification and acknowledgement timestamps for every route assignment/reassignment event, where applicable, to measure performance against the target of a 30% reduction in average end-to-end assignment/reassignment time.
### Smart behaviors (Situation → Outcome)
- 1. If the coordinator confirms a valid route assignment or reassignment → System triggers route synchronisation and automatically sends a notification to the affected driver once synchronisation succeeds.
- 2. If the coordinator selects the same driver without changing the route instructions → System prevents unnecessary duplicate notifications.
- 3. If route synchronisation fails → System displays a failed status and prevents notifications containing outdated route instructions.
- 4. If the driver taps the route change notification → System opens the latest applicable route instructions.
- 5. If the driver acknowledges the updated route → System immediately updates the coordinator's dispatch board to "Acknowledged" and records the timestamp.
- 6. If the driver attempts to acknowledge an outdated route version → System rejects the acknowledgement and displays the latest applicable route version.
- 7. If the coordinator reassigns a route before the previous assignment is acknowledged → System invalidates the previous pending acknowledgement and initiates a new notification workflow.
- 8. If the driver is offline → System displays the notification status as "Pending" without falsely confirming delivery.
- 9. If the driver acknowledges the same route version multiple times → System prevents duplicate acknowledgement records.
- 10. If the driver has not acknowledged the notification → System maintains the "Pending Acknowledgement" status.
- 11. If the driver successfully acknowledges the route and all required timestamps are available → System calculates and displays the end-to-end assignment/reassignment duration.
- 12. If any required timestamp is missing → System displays the duration as "Unavailable" rather than generating an inaccurate value.
- 13. If the coordinator attempts to assign a route without selecting a valid driver → System prevents submission and displays a validation message.
### Technical constraints
- - Use React functional components and useState only for state management.
- - No external APIs or backend services.
- - No authentication, login or user registration.
- - No actual push notification infrastructure.
- - No database or persistent storage.
- - Use predefined mock routes, drivers and assignment data.
- - Simulate route synchronisation, notification delivery and acknowledgement through local state transitions.
- - Generate timestamps locally when simulated events occur.
- - Support coordinator desktop and driver mobile layouts.
- - Use exactly three screens, with error and pending states embedded within them.
- - Keep the Financial Reporting Suite unchanged.
- - Do not introduce external communication integrations.

## 3. The Logistics
### Features out
- - Compliance-related notifications.
- - AI-generated notifications or predictive alerts.
- - WhatsApp, SMS and email integrations.
- - General-purpose in-app messaging or chat.
- - Enterprise notification configuration portal.
- - Complete coordinator dashboard redesign.
- - Route optimisation algorithm enhancements.
- - Financial Reporting Suite changes.
- - General-purpose notification platform modernisation.
- - All SHOULD HAVE and COULD HAVE requirements from the MoSCoW assessment.
### Edge cases & safety guard
- - If no valid driver is selected, the system must prevent route assignment and display a validation message.
- - If route synchronisation fails, the system must display a failed status without sending misleading notifications.
- - If the driver is offline, the system must maintain a pending status without falsely confirming notification delivery.
- - If notification delivery fails, the system must display the failure independently of the route synchronisation status.
- - If the driver opens an outdated notification, the system must display the latest applicable route instructions or indicate that the assignment is no longer valid.
- - If the driver acknowledges the same route version multiple times, the system must record only one acknowledgement.
- - If a route is reassigned before the previous assignment is acknowledged, the system must invalidate the superseded assignment.
- - If the driver does not acknowledge the notification, the system must maintain the pending acknowledgement status.
- - If any required timestamp is missing, the system must display the end-to-end duration as unavailable.
- - Safety Guard: The system must not require drivers to interact with notifications while driving and must instruct them to acknowledge route changes only when safely stopped.
- - Hallucination Guard: The system must never fabricate route instructions, driver locations, notification delivery statuses, acknowledgements or timestamps.
### Decision log
- - Restrict notification functionality to route assignment and reassignment events to directly address the Fleet Coordinator's Moment of Misery and prevent scope expansion into compliance or general-purpose communication.
- - Include reliable route synchronisation and explicit driver acknowledgement within the minimum viable scope, rather than treating notification delivery alone as successful communication.
### Evals
- - Functional Accuracy: Achieve 100% accuracy in driver targeting, route version validation and acknowledgement status across 20 simulated assignment/reassignment scenarios.
- - Time-on-Task: Achieve at least a 30% reduction in average end-to-end route assignment/reassignment time, measured from coordinator initiation to driver acknowledgement against a comparable baseline.
- - Safety and Failure Handling: Successfully handle 100% of defined safety triggers and failure scenarios, with zero false acknowledgements, outdated route confirmations or fabricated data.

## MoSCoW scope
- **Must:** - Automatic notification trigger — Trigger a notification when a route is successfully assigned or reassigned.; - Reliable route synchronisation — Ensure the latest route instructions are available when the driver accesses the notification.; - Targeted push notification — Deliver the notification to the affected driver's mobile application.; - Actionable notification content — Communicate the route change and provide direct access to the updated route.; - Driver acknowledgement — Allow the driver to confirm receipt of the updated route instructions.; - Acknowledgement visibility — Display acknowledged or pending status to the coordinator within the existing dispatch board.; - Basic failure handling — Identify unsuccessful updates and prevent pending or failed notifications from appearing successful.; - Metric instrumentation — Capture assignment initiation, route synchronisation, notification and acknowledgement timestamps.
- **Should:** - Automatic retry mechanism — Retry failed notifications and synchronisation attempts.; - Unacknowledged notification indicator — Highlight route changes pending acknowledgement beyond a defined threshold.; - Manual notification resend — Allow the coordinator to resend an unacknowledged notification.; - Connectivity recovery — Deliver pending updates when a driver reconnects to the network.; - Route change summary — Highlight what has changed compared with the previous route assignment.
- **Could:** - Notification history — Provide visibility of previous route change communications.; - Configurable acknowledgement thresholds — Allow thresholds to be configured for different fleet operating models.; - Notification urgency levels — Distinguish critical changes from routine updates.; - Bulk notification management — Enable notification management across multiple drivers.; - Notification performance dashboard — Provide aggregated communication and acknowledgement insights.
- **Won't (now):** - Compliance-related notifications.; - AI-generated notifications or predictive alerts.; - WhatsApp, SMS and email integrations.; - General-purpose in-app messaging or chat.; - Enterprise notification configuration portal.; - Complete coordinator dashboard redesign.; - Route optimisation algorithm enhancements.; - Financial Reporting Suite changes.; - General-purpose notification platform modernisation.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

