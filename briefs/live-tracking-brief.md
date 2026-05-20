# Product Feature Brief — Live Garment Tracking

**Status:** Approved for discovery
**Author:** Product Team
**Date:** March 3, 2025
**Workblock:** 1 — Tracking & Visibility

---

## What

A real-time tracking view in the SterileFlow app — available on both mobile and web — that shows hospital staff exactly where their garments are in the cleaning pipeline at any given moment.

**Pipeline stages displayed:**

1. Picked Up
2. In Transit to Cleaner
3. At Cleaner
4. Quality Check
5. Out for Delivery
6. Delivered

Each stage shows a timestamp (when it was entered) and, where applicable, an estimated time of completion. Push notifications are sent automatically when a batch moves to a new stage. If the estimated delivery window changes, a proactive notification is sent before the original window closes.

---

## Why Now

This is the right feature to build right now, and the data is unambiguous:

- **3 interviews in Q1 2025** surfaced visibility as the single most common frustration across both active customers and prospects. Every interview conducted this quarter mentioned some version of "we don't know where our garments are." (See: `/research/interviews/`)
- **2 customer churns in Q4 2024** were attributed to lack of visibility. Both churned customers cited — in exit survey responses — that they "never knew where their stuff was." This represents roughly $38K in ARR lost to a fixable product gap.
- **NPS detractor comments** mention tracking 4x more frequently than any other issue. It is the #1 verbatim complaint category in our bi-annual NPS survey.
- **Active customer behavior** reveals workarounds: Marcus Webb (Houston) built his own spreadsheet tracking system; Patricia Osei (Denver) sets recurring calendar reminders to manually check on batch status; Sandra Cho's team uses their admin as a human relay between SterileFlow support and the nursing floor.
- **Prospect blocker:** Robert Kim (Phoenix, 310-bed hospital, currently evaluating SterileFlow) explicitly cited lack of real-time visibility as his primary concern. He is a $28K ARR potential opportunity at risk if we don't show progress.

---

## Hypothesis

If hospital staff can see their garment batch status in real time and receive proactive notifications when status changes or delivery windows shift, then:

- Inbound support tickets related to garment status will drop by 40%
- NPS will improve by 15 points within 90 days of launch
- Feature adoption will reach 60% of active hospital accounts within 60 days

---

## Rough Scope

**In scope:**
- Mobile (iOS + Android) and web app views
- Batch-level tracking (not individual garment tracking in v1)
- 6-stage pipeline display with timestamps
- Estimated delivery time shown from the moment of pickup
- Push notifications at every stage transition
- Proactive notification if ETA changes by more than 1 hour
- Multi-user notification support (e.g., notify both the admin and the nursing coordinator)

**Out of scope (v1):**
- Real-time driver location / map view (privacy considerations — see Open Questions)
- Individual garment-level tracking
- Integration with external systems (CMMS, ERP) — this is a v2 item
- Reporting or analytics based on tracking data — tracked separately on roadmap

---

## Open Questions

| # | Question | Owner | Notes |
|---|---|---|---|
| 1 | Do we show individual garment tracking or batch-level in v1? | PM + Engineering | Batch-level is faster to build and covers 90% of user needs based on interviews. Individual tracking may require RFID infrastructure changes at partner sites. |
| 2 | How do we handle partner cleaners who don't have our app or IoT integration? | Operations + Engineering | ~30% of our cleaning partners currently update batch status manually via a partner portal. We need to decide: enforce app adoption, build manual update flow, or use driver check-in as a proxy. |
| 3 | Do we show the cleaning facility name / address in the tracking view? | Legal + PM | Some partner contracts have confidentiality clauses. Need legal sign-off on what we can display. |
| 4 | What is the notification opt-out / preference model? | PM + Design | Sandra Cho's use case (delegate notifications to admin) is common. We need a per-account notification routing model. |
| 5 | How do we generate ETAs when the cleaning partner's completion time is uncertain? | Engineering | Current system does not collect granular stage completion data from partners. Need to define data inputs for ETA calculation. |

---

## Success Metrics

| Metric | Baseline | Target | Timeframe |
|---|---|---|---|
| Support tickets re: garment status | ~140/month (platform-wide) | -40% (84/month) | 60 days post-launch |
| Feature adoption (% of active hospitals using tracking view) | 0% | 60% | 60 days post-launch |
| Net Promoter Score | 61 | 76 (+15 pts) | 90 days post-launch |

---

## Why This, Before Other Features

The live tracking brief was prioritized over the reporting dashboard (Robert Kim's request) and the multi-user account management feature (Sandra Cho/Patricia Osei use case) because:

1. It addresses the highest-frequency complaint across the most personas
2. It directly reduces support load (a cost center that is scaling faster than revenue)
3. It is a retention feature — fixing a gap that is causing churn — not just a growth feature
4. Partial versions of multi-user notification and reporting can be delivered alongside tracking as lightweight additions without requiring separate tracks

The PRD for this feature should be drafted using the template at `/company/prd-template.md`.
