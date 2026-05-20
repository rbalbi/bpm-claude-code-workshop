# User Stories — Active Batches Dashboard

**Source:** Figma design `nci0dy2jFz9pdnK3HgozQo`, node `2:2`
**Agent:** `/agents/user-story-agent.md` v1.0
**Date:** 2026-05-19
**Author:** Rafael Balbi
**Status:** Draft

---

## Story 1: Active Batches table view

*As Marcus Webb, I want a dedicated dashboard showing all in-progress batches in a table so that I can see every active pickup at a glance without maintaining a shadow spreadsheet.*

**Acceptance criteria:**
- [ ] A new `/inventory` route renders the Active Batches page with a sidebar-and-content layout
- [ ] The table displays columns: Batch ID, Requested, Garments, Stage, Est. Delivery, Status, Actions
- [ ] Each column is sortable by clicking the column header
- [ ] Clicking a row selects it (left border highlight, background change) and persists selection until another row is clicked or the panel is dismissed
- [ ] The table shows a loading skeleton (shimmer rows) while data is being fetched
- [ ] The table shows an empty state ("No active batches. Request a pickup to get started.") when no in-progress records exist

**Technical grounding:**
- **Touches:** New route `/src/app/inventory/page.tsx`; new component `/src/components/inventory/ActiveBatchesTable.tsx`; new `BatchRecord` type extending `ArchiveRecord` with a `stage` field
- **New vs extend:** Net new route and components. `ArchiveRecord` can be extended with `stage: BatchStage` to avoid duplicating the record shape
- **Dependencies:** Requires Story 2 (stage type definition) before the Stage column can render; requires real backend to replace mock data
- **Scope signal:** L — new route, new component tree, new data shape; UI-only pass against mock data is M

---

## Story 2: Batch stage badges

*As Marcus Webb, I want each active batch to display its current pipeline stage as a color-coded badge so that I can instantly identify where a batch is in the cleaning process without opening a detail view.*

**Acceptance criteria:**
- [ ] Each table row shows exactly one stage badge in the Stage column
- [ ] The six valid stages render with distinct badge colors: Picked Up (amber), In Transit (blue), At Cleaner (purple), Quality Check (pink), Out for Delivery (green), Delivered (grey)
- [ ] Badge text matches the stage label exactly — no abbreviations
- [ ] If a batch has no stage data, the cell shows "—" in secondary text, not an empty cell or error

**Technical grounding:**
- **Touches:** New `BatchStage` union type in `/src/lib/` (`'picked-up' | 'in-transit' | 'at-cleaner' | 'quality-check' | 'out-for-delivery' | 'delivered'`); new `StageBadge` component in `/src/components/inventory/`
- **New vs extend:** New type and component. The badge color map can live as a constant in the same file
- **Dependencies:** None — can be built and tested in isolation with mock stage values
- **Scope signal:** S

---

## Story 3: Delayed status indicator

*As Marcus Webb, I want rows with delayed batches to show a visible warning indicator so that I can immediately spot which pickups need attention without reading every row.*

**Acceptance criteria:**
- [ ] The Status column shows one of four states: On Track (green dot), Delayed (amber dot + warning triangle icon + "Delayed" label), No Update (grey dot + "No Update" label), Delivered (dash)
- [ ] The "Delayed" state appears when a batch's current time has passed its estimated delivery window by more than 1 hour
- [ ] Hovering over "No Update" shows a tooltip: "Partner hasn't updated status yet. Last known: [stage] at [time]"
- [ ] Status indicators use both color AND text/icon — color alone is never the only signal (accessibility requirement)
- [ ] Delayed rows do not use a different row background — the Status column alone carries the signal

**Technical grounding:**
- **Touches:** New `BatchStatus` derived type (`'on-track' | 'delayed' | 'no-update' | 'delivered'`); `StatusIndicator` component in `/src/components/inventory/`; delay logic compares `etaAt` to `Date.now()` — currently available on `ArchiveRecord`
- **New vs extend:** Extends `ArchiveRecord.etaAt` (already exists). Delay calculation is new logic, wrappable in a `getBatchStatus(record: ArchiveRecord): BatchStatus` utility in `/src/lib/`
- **Dependencies:** Story 1 (table must exist); Story 2 (stage type must be defined)
- **Scope signal:** S

---

## Story 4: Summary stat cards

*As Marcus Webb, I want a row of summary cards above the table showing counts for In Processing, At Cleaner, Late Alerts, and Delivered Today so that I can assess the overall state of my operation in under 3 seconds without scanning the table.*

**Acceptance criteria:**
- [ ] Four stat cards render above the table: In Processing, At Cleaner, Late Alerts, Delivered Today
- [ ] Each card displays a large numeric count and a unit label (e.g., "12 units", "05 batches", "02 delays", "24 units")
- [ ] "Late Alerts" count and label render in red (`text-danger`) when the value is greater than 0; in default text color when 0
- [ ] Card counts update to reflect the current filtered table state — if a filter is applied, counts reflect filtered results
- [ ] Cards are not clickable in v1 — they are display-only

**Technical grounding:**
- **Touches:** New `StatCardStrip` component in `/src/components/inventory/`; counts derived from the same mock batch array used by the table via `useMemo`
- **New vs extend:** New component; no new data model required — counts are computed from existing `ArchiveRecord` fields (`completedAt`, `etaAt`, `stage`)
- **Dependencies:** Stories 2 and 3 (stage and status types must exist to compute card values correctly)
- **Scope signal:** S

---

## Story 5: Performance metrics strip

*As Diana Reyes, I want to see average turnaround time and compliance rate on the dashboard so that I have a quick read on vendor performance without pulling a separate report.*

**Acceptance criteria:**
- [ ] Two metric cards render below the table: Average Turnaround (in hours, one decimal) and Compliance Rate (as a percentage, one decimal)
- [ ] Average Turnaround shows a week-over-week delta (e.g., "−4.2% from last wk") in green if improving, red if degrading
- [ ] Compliance Rate shows an "EXCELLENT" / "GOOD" / "AT RISK" label based on thresholds (≥98% = Excellent, 90–97.9% = Good, <90% = At Risk)
- [ ] Both values are computed from the mock archive data; the calculation logic is documented so it can be replaced with a real API call later
- [ ] Cards are read-only — no interaction

**Technical grounding:**
- **Touches:** New `PerformanceMetrics` component in `/src/components/inventory/`; new utility functions `calcAvgTurnaround()` and `calcComplianceRate()` in `/src/lib/metrics.ts` operating on `ArchiveRecord[]`
- **New vs extend:** New component and new lib file. `ArchiveRecord` already has `submittedAt`, `etaAt`, `completedAt` — sufficient to compute both metrics
- **Dependencies:** Story 1 (page must exist)
- **Scope signal:** S — mocking debt: `metrics.ts` functions will need to be replaced with API calls when real backend ships

---

## Story 6: Global search

*As Marcus Webb, I want a search bar in the top navigation that filters batches by ID, garment type, or unit tag so that I can jump directly to a specific batch without scrolling the table.*

**Acceptance criteria:**
- [ ] The top app bar contains a search input with placeholder "Search batches, IDs, or units..."
- [ ] Typing filters the Active Batches table in real time (no submit required) after a 300ms debounce
- [ ] Search matches against: Batch ID (exact prefix), garment type label (partial), and unit tag (exact)
- [ ] If no results match, the table shows the empty state: "No batches match your search."
- [ ] Clearing the search field restores the full unfiltered table
- [ ] Search state is NOT persisted in the URL (unlike archive filters — this is a transient session search)

**Technical grounding:**
- **Touches:** New `TopAppBar` component in `/src/components/layout/`; search state lives in `useState` in the inventory page component and is passed down as a filter prop to `ActiveBatchesTable`
- **New vs extend:** New layout component. The filter pattern mirrors the existing `FilterBar` in `/src/components/archive/` — reuse the URL-param-free variant of that pattern
- **Dependencies:** Story 1
- **Scope signal:** S

---

## Story 7: Notification bell with unread badge

*As Diana Reyes, I want a notification bell in the top bar that shows a badge count of unread alerts so that I know at a glance if something needs my attention without checking the table.*

**Acceptance criteria:**
- [ ] The top app bar shows a bell icon with a filled badge when unread notifications exist
- [ ] The badge displays the unread count as a number; counts above 9 display as "9+"
- [ ] The badge is absent (not rendered as "0") when there are no unread notifications
- [ ] Clicking the bell opens a notification dropdown (stories for dropdown content are separate)
- [ ] The unread count decrements when the dropdown is opened (mark-as-read on open)

**Technical grounding:**
- **Touches:** New `NotificationBell` component in `/src/components/layout/`; new `Notification` type in `/src/lib/` (`{ id, type, message, batchId, createdAt, read }`)
- **New vs extend:** Net new — no notification model or state exists anywhere in the codebase
- **Dependencies:** Requires a notification data source; in v1 this can be mock data in `/src/lib/mock-notifications.ts`. Real-time delivery (websocket/push) is out of scope for this story
- **Scope signal:** M — new type, new component, new mock data file; real-time delivery is XL and a separate story

---

## Story 8: Sidebar navigation

*As Marcus Webb, I want persistent sidebar navigation with links to Dashboard, Inventory, Sterile Processing, Work Orders, Compliance, and Settings so that I can move between sections without losing my place in the current view.*

**Acceptance criteria:**
- [ ] The sidebar renders on all authenticated pages at 260px fixed width
- [ ] The active route's nav item is visually distinct (filled background, bold label)
- [ ] Nav items link to: `/dashboard`, `/inventory`, `/sterile-processing`, `/work-orders`, `/compliance`, `/settings`
- [ ] Routes that don't exist yet render a "Coming soon" placeholder page — they do not 404
- [ ] The sidebar collapses to icon-only at viewport widths below 1280px (icons remain, labels hide)
- [ ] Profile and Support links appear at the bottom of the sidebar, separated by a horizontal rule

**Technical grounding:**
- **Touches:** New `Sidebar` component in `/src/components/layout/`; root layout update in `/src/app/layout.tsx` to wrap all routes in the sidebar shell
- **New vs extend:** The existing `layout.tsx` is a minimal root HTML shell. Adding the sidebar changes the layout for all existing routes (`/requests/new`, `/archive`) as well — coordinate with teams owning those pages
- **Dependencies:** None — can ship independently; existing routes gain the sidebar automatically once layout is updated
- **Scope signal:** M — layout change affects all routes; icon-only collapse behavior adds complexity

---

## Dependency map

```
Story 2 (stage type)
  └── Story 3 (status indicator)
        └── Story 4 (stat cards)

Story 8 (sidebar + layout)
  └── Story 1 (active batches route)
        ├── Story 4 (stat cards)
        ├── Story 5 (metrics strip)
        ├── Story 6 (search)
        └── Story 7 (notification bell)
```

## Mocking debt

Stories 1–7 can all ship as UI-only against mock data. The following stories contain logic that must be replaced when the real backend ships:

| Story | Mocking debt |
|---|---|
| Story 3 | `getBatchStatus()` compares against `ArchiveRecord.etaAt` — needs real partner stage data |
| Story 4 | Stat card counts derived from mock array — needs API aggregate endpoint |
| Story 5 | `calcAvgTurnaround()` and `calcComplianceRate()` operate on mock records — needs real metrics API |
| Story 7 | Notifications sourced from `mock-notifications.ts` — needs real notification service |

---

*Last updated: 2026-05-19 by Rafael Balbi*
*Figma source: `nci0dy2jFz9pdnK3HgozQo` node `2:2`*
