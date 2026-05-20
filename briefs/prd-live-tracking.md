# PRD — Live Garment Tracking

**Document status:** Draft
**Author:** Rafael Balbi
**Date:** 2026-05-19
**Version:** 0.1
**Reviewers:** Engineering Lead, Design, Operations

---

## 1. Problem Statement

Hospital staff who use SterileFlow have no visibility into what happens to their garments between pickup and delivery. The app confirms that a pickup occurred, then goes silent until the batch arrives — or fails to arrive. When a delivery is delayed, users find out from a nurse opening an empty cabinet, not from SterileFlow.

This gap affects every active persona we've studied:

- **Diana Reyes** (Hospital Director, 180-bed, Austin): *"I submitted a request two weeks ago, and I genuinely had no idea — I couldn't tell you on day two whether they were at the cleaner, in transit, lost. I had no information at all."* She nearly churned in Q4 2024 after a 36-hour delay she found out about through floor staff.
- **Marcus Webb** (Facilities Manager, 220-bed, Houston): Built a shadow Google Sheet with manual return estimates and a formula to flag overdue batches — 45–60 minutes of maintenance per week — because the app provides no status data.
- **Patricia Osei** (Hospital Administrator, 90-bed, Denver): Sets a recurring calendar reminder two days after every pickup to manually check on garment status.
- **Sandra Cho** (Head of Nursing, 150-bed, Denver): Her team found out about a delayed December batch only after the shift started and nurses were without scrubs.
- **Robert Kim** (Prospect, 310-bed, Phoenix): Evaluating SterileFlow vs. Cintas. Named lack of real-time visibility as the primary blocker to switching. Decision deadline: July 2026.

**Measured business impact:** Two customer churns in Q4 2024 cited visibility as the primary reason — approximately $38K ARR lost. Tracking is the #1 verbatim complaint in NPS surveys, mentioned 4× more than any other issue. Current NPS is 61. Support handles ~140 garment-status tickets per month.

---

## 2. Goals & Success Metrics

**Objective:**
> Give hospital staff the same confidence in their garment delivery that they have in their pickup — so that SterileFlow is the source of truth, not a source of anxiety.

**Key Results:**
- KR1: Inbound support tickets related to garment status reduced from ~140/month to ≤84/month (−40%) within 60 days of launch
- KR2: Tracking feature adopted by ≥60% of active hospital accounts within 60 days of launch
- KR3: Net Promoter Score improves from 61 to ≥76 within 90 days of launch

**Primary business goal:** Retention

---

## 3. Target Persona(s)

**Primary persona:** Marcus Webb — the operational power user. He needs per-batch status, threshold-based alerts, and enough data to stay ahead of problems without babysitting a screen. If the feature works for Marcus, it works for the most demanding use case.

**Secondary personas:**
- **Diana Reyes** — needs proactive notification when anything changes, not granular data. Status + push alert is enough.
- **Patricia Osei** — wants to eliminate her manual calendar reminders and stop acting as a relay between her nursing coordinator and SterileFlow.
- **Sandra Cho** — consumes tracking information through her admin, Keisha. The feature must support notification delegation.

**Not targeted by this feature:** Robert Kim (prospect) is a secondary beneficiary — visibility progress may influence his July decision — but the feature is designed for existing customers, not to close a specific deal.

---

## 4. Proposed Solution

### Overview

Add a **batch-level tracking view** to the SterileFlow mobile (iOS + Android) and web app, visible from the moment of pickup until delivery confirmation. Alongside the view, introduce **proactive push/email notifications** at each stage transition and when estimated delivery windows change.

### Pipeline Stages

Each active batch displays its current stage, the timestamp when it entered that stage, and an estimated time to the next stage or to delivery:

1. **Picked Up** — timestamp + estimated delivery window
2. **In Transit to Cleaner** — estimated arrival at cleaning partner
3. **At Cleaner** — estimated completion of cleaning
4. **Quality Check** — estimated duration
5. **Out for Delivery** — estimated delivery window narrows to a 1–2 hour slot
6. **Delivered** — delivery timestamp, batch confirmed

### Notifications

- Push notification (and optional email) sent at every stage transition
- If estimated delivery window shifts by more than 1 hour, a proactive notification is sent *before* the original window closes — not after
- Notification recipients are configurable per account: the account owner can add up to 3 additional notification contacts (e.g., nursing coordinator, facilities admin) without requiring them to have a full SterileFlow login

### What Changes in the Current Flow

Today: request submitted → "Pickup Confirmed" notification → silence → garments arrive (or don't).

After: request submitted → "Pickup Confirmed" notification → status view available immediately → stage-by-stage updates → proactive alert if ETA shifts → "Delivered" confirmation.

The request submission flow does not change. Tracking is additive — it appears as a new view on any in-progress or recent batch.

---

## 5. User Stories

**Story 1:**
As Marcus Webb, I want to see the current stage and estimated delivery time for every active batch so that I can close my tracking spreadsheet and manage garment status directly in SterileFlow.

*Acceptance criteria:*
- [ ] Every active batch shows its current stage (one of the 6 defined stages), the timestamp when it entered that stage, and an estimated delivery window
- [ ] The tracking view is accessible from both the mobile app and the web app
- [ ] Batches remain visible in the tracking view for at least 24 hours after delivery confirmation
- [ ] If stage data is not yet available (e.g., partner has not updated), the view shows "Last known status: [stage] as of [timestamp]" rather than an empty state

**Story 2:**
As Diana Reyes, I want to receive a push notification the moment my estimated delivery window changes so that I find out about delays before my staff does.

*Acceptance criteria:*
- [ ] A notification is sent when the estimated delivery time shifts by more than 1 hour in either direction
- [ ] The notification is sent before the original estimated delivery window closes
- [ ] Notification text includes: batch identifier, original estimated window, new estimated window
- [ ] Notification is sent via push (mobile) by default; user can opt in to email as an additional channel
- [ ] Notification preferences are configurable per account in settings

**Story 3:**
As Patricia Osei, I want to add my nursing coordinator as a notification recipient for active batches so that she receives delivery updates directly and I stop being the relay between her and SterileFlow.

*Acceptance criteria:*
- [ ] Account owner can add up to 3 additional notification contacts (name + email or phone number)
- [ ] Additional contacts receive the same stage-transition and ETA-change notifications as the account owner
- [ ] Additional contacts do not require a SterileFlow login to receive notifications
- [ ] Account owner can remove or update notification contacts at any time from account settings
- [ ] Notification contacts can opt out of individual notification types (e.g., stage transitions only, not delivery confirmation)

**Story 4:**
As Sandra Cho, I want batch tracking to reflect the correct delivery time window with enough lead time that my admin can act on it so that shift-start scrub shortages don't happen.

*Acceptance criteria:*
- [ ] Estimated delivery window is shown as a specific time range (e.g., "Tuesday, 6–8am"), not a day-level estimate
- [ ] ETA updates are pushed as soon as the system detects a change — not batched or delayed
- [ ] If a batch is at risk of missing a shift-start window (configurable per account), an alert is sent at least 4 hours before that window

---

## 6. Out of Scope

- **Real-time driver location / map view:** Deferred to v2. Privacy considerations with partner contracts and driver data require separate legal review. Interview data shows users want accurate ETAs, not maps — Sandra explicitly said she doesn't need to see "which specific scrubs are in the wash."
- **Individual garment-level tracking:** Deferred to v2. Requires RFID infrastructure changes at cleaning partner sites. Batch-level tracking covers the stated need for all five interviewees.
- **Integration with external systems (CMMS, ERP, webhooks):** Marcus Webb requested webhook support — this is a high-value request but a separate worktrack. Delivering it alongside tracking risks delaying both.
- **SLA / performance reporting and data export:** Robert Kim's core request. Tracked separately on the roadmap. Some tracking data generated by this feature will become the foundation for that reporting feature.
- **Multi-seat login / role-based access:** The notification contact model (up to 3 contacts, no login required) is a lightweight proxy for multi-user access. Full role-based account management is a larger project and deferred.

---

## 7. Open Questions

| # | Question | Owner | Target Resolution Date |
|---|---|---|---|
| 1 | How do we handle the ~30% of cleaning partners who currently update batch status manually via the partner portal? Do we enforce app adoption, build a dedicated manual-update flow, or use driver check-in as a stage proxy? | Operations + Engineering | 2026-06-06 |
| 2 | How do we generate accurate ETAs when the cleaning partner's completion time is uncertain? What data inputs does engineering need from partners, and what fallback logic applies when data is missing? | Engineering | 2026-06-06 |
| 3 | Can we display the cleaning facility name and address in the tracking view, or do partner confidentiality clauses restrict this? | Legal + PM | 2026-06-13 |
| 4 | What is the data model for notification contacts — stored per account, per batch, or both? Does it need consent/opt-in flow for non-login contacts (GDPR / CAN-SPAM)? | Engineering + Legal | 2026-06-13 |
| 5 | What is the source of truth for batch stage transitions when a partner has no app integration? Is stage data manually entered, inferred from driver GPS, or some combination? | Operations | 2026-06-06 |

---

## 8. Timeline & Milestones

| Milestone | Owner | Target Date |
|---|---|---|
| Discovery complete (open questions resolved) | PM | 2026-06-13 |
| Design mockups ready | Design | 2026-06-27 |
| Engineering kickoff | Engineering Lead | 2026-06-30 |
| Partner data pipeline confirmed (stage update mechanism) | Operations + Engineering | 2026-07-11 |
| Internal beta / dogfood | QA + PM | 2026-07-25 |
| QA complete | QA | 2026-08-01 |
| Launch to 10% of users (Marcus Webb, Patricia Osei as named beta accounts) | PM | 2026-08-08 |
| Full rollout | Engineering | 2026-08-22 |

> **Note:** Robert Kim's Cintas contract renewal decision is due in July 2026. The 10% beta launch by August 8 falls after his deadline. If closing that account is a priority, we should discuss whether a design preview or early access offer to Robert could be made before full build is complete.

---

*Last updated: 2026-05-19 by Rafael Balbi*
