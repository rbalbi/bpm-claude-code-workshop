# PRD — Platform Internationalization (Spanish-Language Support & Mexico Expansion)

**Document status:** Draft
**Author:** Priya Nair, Product
**Date:** 2026-05-19
**Version:** 0.1
**Reviewers:** Engineering Lead, VP Sales, Legal, CS

---

## 1. Problem Statement

SterileFlow's platform is English-only. As we expand into markets where English is not the primary operating language — and as our existing US customer base increasingly includes facilities with Spanish-speaking staff — this creates a meaningful barrier to adoption and daily use.

Two distinct problems converge here:

**Problem A — US facilities with Spanish-speaking staff.** Marcus Webb (Facilities Manager, Houston TX) noted in a February 2025 interview that his facilities team includes several staff members whose primary language is Spanish. They rely on him or a bilingual colleague to navigate the SterileFlow app and interpret notifications. In Houston's Texas Medical Center cluster — one of our highest-density prospect pools — a significant portion of facilities and housekeeping staff are Spanish-dominant. English-only UI creates dependency bottlenecks and increases the chance of request errors.

**Problem B — Mexico City expansion (planned Q4 2026).** Sales has a signed letter of intent with Hospital Ángeles Metropolitano in Mexico City (480 beds), contingent on the platform supporting Spanish-language interface and Mexican address formats. This is a $38,000 ARR opportunity that cannot close without basic i18n infrastructure. A Q3 2025 outbound pilot in Mexico City produced 11 qualified leads — all of which stalled on the same blocker: the platform is in English, invoicing is in USD, and pickup scheduling uses US address formats.

Leaving this unsolved means: (1) missed revenue from the Mexico City pipeline, (2) ongoing friction for Spanish-speaking staff at existing US accounts, and (3) no ability to pursue future Latin American markets without rebuilding from scratch.

---

## 2. Goals & Success Metrics

**Objective:**
> Make SterileFlow accessible to Spanish-speaking hospital staff and unlock the Mexico City market by shipping a localized Spanish experience across web and mobile.

**Key Results:**
- KR1: Close the Hospital Ángeles Metropolitano contract (and 2 additional Mexico City hospitals) by Q1 2027, generating $90K+ in new ARR
- KR2: Reduce pickup request errors attributable to language confusion (tracked via CS tickets tagged "language/form issue") from current baseline of ~14/month to fewer than 3/month by Q4 2026
- KR3: Achieve 80%+ Spanish-language session adoption among users who set Spanish as their preferred language within 60 days of launch
- KR4: Enable engineering to add a third locale (e.g., Portuguese for Brazil) in under 3 sprint cycles, establishing the i18n foundation as reusable infrastructure

**Primary business goal:** Growth (new market entry + reduced friction in existing accounts)

---

## 3. Target Persona(s)

**Primary persona:** Facilities Manager (Marcus Webb archetype) — day-to-day app user who coordinates pickups and delegates tasks to Spanish-speaking team members. Needs the UI to work for their whole team, not just themselves.

**Secondary persona(s):**
- Hospital Director (Diana Reyes archetype) — Mexico City version. Spanish is the primary business language. Expects contracts, invoices, and compliance documents in Spanish.
- Nursing Coordinator — Spanish-speaking admin who handles pickup requests on behalf of the Head of Nursing. Currently blocked from using the app independently.

**Not targeted by this feature:**
- Sandra Cho (Head of Nursing) — low app engagement; language barriers are not her primary pain point. Notifications are in scope but the primary Head of Nursing persona is deprioritized for this release.
- Cleaning crew / dispatch partners — crew-side app localization is a separate workstream and is explicitly out of scope for this PRD.

---

## 4. Proposed Solution

Ship a Spanish-language locale across all SterileFlow surfaces (web app, iOS, Android, and transactional emails/push notifications), with Mexican address and phone number format support. The feature is delivered as a user-selectable language preference, not auto-detected, to give hospital admins control over what their team sees.

**Language preference setting:**
Users can set their preferred language in account settings (individual level). Hospital admins can also set a facility-level default, which becomes the out-of-the-box experience for new users added under that account.

**Surfaces translated in v1:**
- Full web app UI (all screens available to hospital-side users)
- iOS and Android apps (hospital-side user flows only)
- Pickup request and confirmation flows
- Status notifications (push and email): pickup confirmed, in-process, out for delivery, delivered
- Invoice and billing summary emails
- Error messages and form validation copy

**Mexican locale additions (mx locale):**
- Address format: street name + exterior number + interior number + colonia + municipality + state + postal code
- Phone format: +52 prefix, 10-digit formatting
- Date format: DD/MM/YYYY
- Currency display: MXN with correct symbol and formatting (invoicing currency configuration handled separately by Finance/CS onboarding — not self-serve in v1)

**What the user experiences:**
A Facilities Manager in Mexico City opens the SterileFlow web app, goes to Settings → Language → selects "Español (México)." All UI labels, form fields, button text, error messages, and email notifications switch to Spanish. The pickup request form now accepts Mexican address format. Confirmation emails arrive in Spanish. Their staff, who they've added as sub-users, inherit the facility-level default unless they override it.

---

## 5. User Stories

**Story 1:**
As a Facilities Manager with a Spanish-speaking team, I want to set Spanish as the default language for our facility account so that my team members can use SterileFlow independently without needing me to translate the interface.

*Acceptance criteria:*
- [ ] A facility admin can set a facility-level default language in account settings
- [ ] New sub-users added to the account see the interface in the facility's default language on first login
- [ ] Existing sub-users are prompted to select a language preference on next login if none is set
- [ ] The language preference is persisted per user and survives session logout
- [ ] Switching language takes effect immediately without requiring a page reload or app restart

**Story 2:**
As a Hospital Director in Mexico City, I want to receive pickup confirmation and delivery notifications in Spanish so that I can forward them to my team without having to translate the content.

*Acceptance criteria:*
- [ ] Push notifications for pickup confirmed, in-process, out for delivery, and delivered are fully translated into Spanish when the user's language preference is set to Español
- [ ] Transactional emails (confirmation, status update, delivery receipt) are sent in the user's language preference, not the system default
- [ ] Email subject lines are also in Spanish — no mixed-language subjects
- [ ] Date and time in notifications use DD/MM/YYYY and 24-hour format for the mx locale
- [ ] Fallback to English if a translation string is missing (with an alert to the i18n pipeline so the gap is flagged)

**Story 3:**
As a Facilities Manager at a Mexico City hospital, I want to enter our hospital's address in the correct Mexican format when setting up a pickup location so that our drivers can find us and our compliance records reflect our actual address.

*Acceptance criteria:*
- [ ] The pickup location form renders Mexican address fields (calle, número exterior, número interior, colonia, municipio, estado, código postal) when the mx locale is active
- [ ] All address fields support UTF-8 characters including accented characters (á, é, í, ó, ú, ñ, ü)
- [ ] Phone number field accepts and formats +52 (Mexico) numbers correctly
- [ ] Saved addresses display in the correct Mexican format in order history and pickup details
- [ ] The US address form is unchanged for en-US locale users

**Story 4:**
As a Product/Engineering team, I want the i18n infrastructure to be locale-agnostic so that adding a third language (e.g., Portuguese/Brazil) requires only translation strings and locale configuration — not code changes.

*Acceptance criteria:*
- [ ] All user-visible strings are externalized into locale files (no hardcoded English strings in UI components after this release)
- [ ] Adding a new locale requires only: a new translation file, a locale config entry (date format, phone format, currency symbol), and a QA pass — no new components or routing changes
- [ ] CI pipeline includes a check that flags any new hardcoded strings introduced after the i18n rollout

---

## 6. Out of Scope

- **Crew-side app localization:** Dispatch and cleaning crew interfaces will be addressed in a separate workstream. Crew partner network in Mexico is not yet established — localization follows partner onboarding, not the reverse.
- **Portuguese / Brazil locale:** Identified as next target market. Infrastructure built in this PRD supports it; translation and locale config are deferred to a follow-on sprint after Spain pilot validation.
- **Self-serve currency switching (MXN billing):** Mexico City accounts will be invoiced in USD in v1, converted at time of billing by Finance. MXN invoicing requires payment processor changes and is deferred to v2.
- **Automated language detection:** We will not auto-detect language from browser/device settings in v1. User-controlled preference avoids surfacing Spanish to English-speaking users at bilingual facilities who share logins.
- **Legal/compliance document translation:** Cleaning compliance certificates and chain-of-custody manifests will remain in English in v1. Mexican regulatory requirements for these documents are under legal review — translation will follow that review.
- **Customer-facing help center / knowledge base:** Support documentation translation is a CS-owned workstream. Out of scope for this engineering release.

---

## 7. Open Questions

| # | Question | Owner | Target Resolution Date |
|---|---|---|---|
| 1 | What is the legal requirement for invoices and compliance documents in Mexico? Do they need to be in Spanish by law for the Ángeles contract to close? | Legal (Maria Santos) | 2026-06-06 |
| 2 | Will MXN currency display on invoices (even if billed in USD) be required by the Ángeles procurement team, or is USD-denominated billing acceptable in v1? | Sales / CS (Deja Okafor) | 2026-06-06 |
| 3 | Do we have a vetted Spanish translation partner, or will translations be handled internally? What is the review process for translation quality? | Product / Engineering | 2026-06-13 |
| 4 | Are there any HIPAA or Mexican healthcare data residency requirements that affect where Mexico City customer data can be stored? | Legal + Engineering (Infra) | 2026-06-20 |
| 5 | Should the locale setting be exposed to hospital admins at the individual user level, or should it be admin-controlled only to ensure consistency within a facility? | Product (decision needed before design kickoff) | 2026-06-06 |

---

## 8. Timeline & Milestones

| Milestone | Owner | Target Date |
|---|---|---|
| Discovery complete (legal questions resolved, translation partner selected) | Product + Legal | 2026-06-20 |
| Design mockups ready (Spanish UI, mx address form, settings flow) | Design | 2026-07-11 |
| Engineering kickoff | Engineering | 2026-07-14 |
| String externalization complete (all hardcoded strings moved to locale files) | Engineering | 2026-08-01 |
| Spanish translation pass complete (all strings translated and reviewed) | Engineering + Translation Partner | 2026-08-22 |
| mx locale config complete (address, phone, date formats) | Engineering | 2026-08-22 |
| Internal beta / dogfood (team testing with Spanish-language accounts) | Product + CS | 2026-09-05 |
| QA complete | QA | 2026-09-19 |
| Soft launch to Hospital Ángeles Metropolitano (closed beta) | CS + Product | 2026-10-01 |
| Full rollout — Spanish locale available to all users | Engineering | 2026-10-17 |

---

*Last updated: 2026-05-19 by Priya Nair*
