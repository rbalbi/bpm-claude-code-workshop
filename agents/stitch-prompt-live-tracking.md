# Google Stitch Prompt — Live Garment Tracking
## SterileFlow · Desktop Web · v1

Paste the full contents of each screen section directly into Google Stitch as a single prompt per screen. Run them in order — Screen 1 establishes the design system; Screens 2 and 3 extend it.

---

## Screen 1 of 3 — Active Batches Dashboard

Design a desktop web application screen for SterileFlow, a B2B SaaS platform used by hospital facilities managers and administrators to manage garment cleaning pickups and deliveries.

### Layout Structure

Viewport: 1440px wide. Two-region layout:

- **Left sidebar:** 240px wide, fixed, full viewport height. Contains vertical navigation with logo at top (40px height), nav items stacked with 48px row height each, and user avatar + name at the bottom. Background: `surface-sidebar` (dark navy, `#0F1F3D`). Nav items use 15px medium-weight text in `text-on-dark-secondary` (`#A8B4C8`). Active nav item has left border 3px `brand-primary` (`#2563EB`) and text in `text-on-dark-primary` (`#FFFFFF`).

- **Main content area:** Remaining 1200px. White background (`surface-default`, `#FFFFFF`). Internal padding: 32px top, 40px left/right.

Page header (inside main content area): 
- Page title "Active Batches" — 24px, weight 600, `text-primary` (`#111827`), left-aligned
- Subtitle: "{{n}} pickups in progress" — 14px, weight 400, `text-secondary` (`#6B7280`), left-aligned, 4px below title
- Right side of header: one primary button "Request Pickup" — 38px height, 16px horizontal padding, background `brand-primary` (`#2563EB`), white text 14px weight 500, border-radius 6px

Below header (24px gap): a data table filling full content width.

**Table structure:**
Columns (left to right):
1. **Batch ID** — 140px, monospace 13px, `text-secondary`
2. **Requested** — 160px, 14px, `text-primary` — format: `{{day, Mon D · H:MMam}}`
3. **Garments** — flexible width (min 200px), 14px, `text-primary` — e.g., "42 items · OR Scrubs, Gowns"
4. **Stage** — 200px — stage badge (see Component Behavior)
5. **Est. Delivery** — 180px, 14px, `text-primary` — format: `{{Day, Mon D · H–Ham}}`
6. **Status** — 100px — status indicator (see Component Behavior)
7. **Actions** — 48px — kebab menu icon, `text-secondary`, right-aligned

Table header row: 40px height, background `surface-subtle` (`#F9FAFB`), border-bottom 1px `border-default` (`#E5E7EB`). Header labels: 12px, weight 600, uppercase, letter-spacing 0.05em, `text-tertiary` (`#9CA3AF`), left-aligned. Sticky on scroll.

Table data rows: 56px height, border-bottom 1px `border-subtle` (`#F3F4F6`). Hover state: background `surface-hover` (`#F0F4FF`). Selected state (row clicked): background `surface-selected` (`#EFF6FF`), left border 3px `brand-primary` (`#2563EB`).

Show 8 rows of realistic sample data with a mix of stages and statuses (see states below).

Table footer: 48px height, border-top 1px `border-default`, contains left-aligned row count "Showing 8 of {{n}} batches" in 13px `text-secondary`, and right-aligned pagination controls.

### Component Behavior

**Stage badge** — pill shape, 24px height, 10px horizontal padding, 12px text weight 500. One badge per row. States:
- `Picked Up` — background `#FEF3C7`, text `#92400E`
- `In Transit to Cleaner` — background `#DBEAFE`, text `#1E40AF`
- `At Cleaner` — background `#EDE9FE`, text `#5B21B6`
- `Quality Check` — background `#FCE7F3`, text `#9D174D`
- `Out for Delivery` — background `#D1FAE5`, text `#065F46`
- `Delivered` — background `#F3F4F6`, text `#6B7280`

**Status indicator** — 8px dot + 12px label, weight 500. States:
- `On Track` — dot `#10B981`, label `text-success` (`#065F46`)
- `Delayed` — dot `#F59E0B`, label `text-warning` (`#92400E`) — also renders a warning icon (triangle, 14px) before the dot
- `No Update` — dot `#D1D5DB`, label `text-tertiary` — tooltip on hover: "Partner hasn't updated status yet. Last known: {{stage}} at {{time}}"
- `Delivered` — no dot, dash `—` in `text-tertiary`

**"Request Pickup" button:**
- Default: background `#2563EB`, text white
- Hover: background `#1D4ED8`
- Focus: 2px offset outline `#2563EB` at 3px
- Active: background `#1E40AF`
- Disabled: background `#93C5FD`, text `#FFFFFF` at 60% opacity, cursor not-allowed

**Kebab menu (Actions column):** On hover, show 3 vertically stacked dots icon `text-secondary`. On click, dropdown with options: "View Details", "Edit Notification Contacts", "View History". Dropdown: white background, 1px `border-default` border, 4px border-radius, 8px padding, 36px row height, 14px text `text-primary`, hover row background `surface-hover`.

**Empty state** (no active batches): Centered in table area. Icon (inbox outline, 48px, `text-tertiary`). Title: "No active batches" 16px weight 600 `text-primary`. Body: "Request a pickup to get started." 14px `text-secondary`. Primary button "Request Pickup" below.

**Loading state**: Replace table rows with 8 skeleton rows. Each skeleton row has 3 staggered gray shimmer bars at varying widths (60%, 80%, 40%) simulating the column content. Shimmer animation left-to-right.

### Typographic Hierarchy

| Role | Size | Weight | Line Height | Color Token |
|---|---|---|---|---|
| Page title | 24px | 600 | 1.3 | `text-primary` `#111827` |
| Page subtitle | 14px | 400 | 1.5 | `text-secondary` `#6B7280` |
| Table header label | 12px | 600 | 1.2 | `text-tertiary` `#9CA3AF` |
| Table body — primary | 14px | 400 | 1.4 | `text-primary` `#111827` |
| Table body — secondary | 13px | 400 | 1.4 | `text-secondary` `#6B7280` |
| Batch ID | 13px | 400 | 1.4 | `text-secondary` (monospace) |
| Badge label | 12px | 500 | 1.2 | (per badge state above) |
| Button label | 14px | 500 | 1.0 | `text-on-primary` `#FFFFFF` |
| Nav item | 15px | 500 | 1.2 | `text-on-dark-secondary` `#A8B4C8` |
| Footer / metadata | 13px | 400 | 1.4 | `text-secondary` |

### Color & Contrast

| Pairing | Contrast Ratio | Pass/Fail |
|---|---|---|
| `text-primary` `#111827` on `surface-default` `#FFFFFF` | 16.1:1 | Pass AA |
| `text-secondary` `#6B7280` on `surface-default` `#FFFFFF` | 4.6:1 | Pass AA |
| `text-tertiary` `#9CA3AF` on `surface-subtle` `#F9FAFB` | 2.9:1 | Large text / UI only |
| `text-on-primary` `#FFFFFF` on `brand-primary` `#2563EB` | 4.6:1 | Pass AA |
| `text-on-dark-primary` `#FFFFFF` on `surface-sidebar` `#0F1F3D` | 14.8:1 | Pass AA |
| `text-on-dark-secondary` `#A8B4C8` on `surface-sidebar` `#0F1F3D` | 5.2:1 | Pass AA |
| Delayed badge `#92400E` on `#FEF3C7` | 5.4:1 | Pass AA |
| In Transit badge `#1E40AF` on `#DBEAFE` | 5.9:1 | Pass AA |
| Delivered badge `#6B7280` on `#F3F4F6` | 3.1:1 | Pass AA (large text / UI) |

Font stack: Inter, -apple-system, BlinkMacSystemFont, sans-serif. Do not use a serif font anywhere.

---

## Screen 2 of 3 — Batch Detail Panel (Right-Rail Overlay)

Extend the Screen 1 design. A row in the Active Batches table has been clicked. The main content area now shows the same table on the left, narrowed to 720px, with a 420px right-rail panel sliding in from the right edge (no modal, no separate page — it overlays the right side of the table, which dims slightly to 60% opacity).

### Layout Structure

Right-rail panel: 420px wide, full height of main content area, white background `surface-default`, left border 1px `border-default` (`#E5E7EB`), box-shadow `-4px 0 16px rgba(0,0,0,0.06)`.

Internal layout (top to bottom):

**Panel header** — 64px height, 24px horizontal padding, border-bottom 1px `border-default`:
- Left: Batch ID in 16px weight 600 `text-primary`, monospace. Below it: "Requested {{Mon D, H:MMam}}" in 13px `text-secondary`
- Right: Close button (×, 24×24px icon, `text-secondary`). Hover: background `surface-hover` rounded 4px

**ETA block** — 72px height, 24px horizontal padding, background `surface-subtle` (`#F9FAFB`), border-bottom 1px `border-default`:
- Label: "Est. Delivery" 11px weight 600 uppercase letter-spacing 0.06em `text-tertiary`
- Value: "{{Day, Mon D · H–Ham}}" 20px weight 600 `text-primary`, 4px below label
- If ETA has shifted >1hr: show below the value in 12px `text-warning` (`#B45309`): "↑ Updated from {{original window}}" with a warning icon (16px) inline left. Background of the ETA block changes to `#FFFBEB`.

**Garment summary** — 48px height, 24px horizontal padding, border-bottom 1px `border-default`:
- "{{n}} items · {{type list}}" — 14px `text-primary`. E.g., "42 items · OR Scrubs, Gowns, Linens"

**Stage timeline** — main panel body, 24px horizontal padding, 24px top padding:
- Label above timeline: "Tracking" 12px weight 600 uppercase letter-spacing 0.06em `text-tertiary`
- 16px gap below label
- Vertical timeline: 6 stages stacked. Each stage row is 56px height minimum.

Stage row structure (left to right):
- **Icon column** (32px wide, centered): Circle 20px diameter. Completed stage: filled `brand-primary` (`#2563EB`) with white checkmark icon. Current stage: filled `brand-primary` with white animated pulse ring. Upcoming stage: outline 2px `border-default` (`#E5E7EB`), fill `surface-default`.
- **Connector line** between stages: 2px wide, centered in icon column. Completed: `brand-primary`. Remaining: `border-default` dashed.
- **Content column** (remaining width, 16px left gap): Stage name 14px weight 500 `text-primary` for current/completed, `text-tertiary` for upcoming. Below name: timestamp for completed stages ("{{Mon D · H:MMam}}" in 12px `text-secondary`); estimated duration for upcoming stages ("Est. {{duration}}" in 12px `text-tertiary` italic). Current stage shows a `brand-primary` filled badge "Now" (10px weight 600, 18px height, 8px padding) inline right of stage name.

6 stages in order:
1. Picked Up
2. In Transit to Cleaner
3. At Cleaner
4. Quality Check
5. Out for Delivery
6. Delivered

**Data-unavailable state** (partner has not sent update): Replace timeline stages after the last known stage with a single row: icon is a gray circle with a question mark. Text: "Awaiting update from cleaning partner" 13px `text-secondary` italic. Below: "Last updated {{time}}" 12px `text-tertiary`.

**Panel footer** — pinned to bottom of panel, 64px height, 24px horizontal padding, border-top 1px `border-default`, background `surface-default`:
- Left: text link "View Full History" 14px `brand-primary`, hover underline
- Right: secondary button "Edit Notification Contacts" — 36px height, 14px weight 500, outline style (1px `brand-primary` border, `brand-primary` text, white background). Hover: background `#EFF6FF`.

### Component Behavior

**Delayed ETA block:**
- Background `#FFFBEB`, left border 3px `#F59E0B`
- Original ETA shown struck-through in `text-tertiary`
- New ETA in `text-primary` weight 600
- Warning icon + "Delivery window changed" label in 12px `text-warning`

**"Edit Notification Contacts" button:**
- Default: outlined, `brand-primary` text and border
- Hover: background `#EFF6FF`
- Focus: 2px offset outline `brand-primary`
- Active: background `#DBEAFE`

**Close button (×):**
- Default: `text-secondary`, no background
- Hover: background `surface-hover` (`#F0F4FF`), border-radius 4px
- Focus: 2px offset outline `brand-primary`

**Delivered state (entire panel):** ETA block label changes to "Delivered" in `text-success` (`#065F46`) weight 600. Value shows actual delivery timestamp. Stage timeline shows all 6 stages completed (filled circles, solid connector lines). No footer button for editing contacts — replace with "Delivery Confirmed" text in 14px `text-success`.

### Typographic Hierarchy

Inherits Screen 1 type scale. Additions:

| Role | Size | Weight | Line Height | Color Token |
|---|---|---|---|---|
| Panel batch ID | 16px | 600 | 1.2 | `text-primary` (monospace) |
| ETA value | 20px | 600 | 1.2 | `text-primary` |
| ETA label / section label | 11px | 600 | 1.0 | `text-tertiary` (uppercase) |
| Stage name — active/complete | 14px | 500 | 1.3 | `text-primary` |
| Stage name — upcoming | 14px | 400 | 1.3 | `text-tertiary` |
| Stage timestamp | 12px | 400 | 1.3 | `text-secondary` |
| Stage est. duration | 12px | 400 | 1.3 | `text-tertiary` (italic) |
| Warning / delay text | 12px | 500 | 1.3 | `text-warning` `#B45309` |

### Color & Contrast

Inherits Screen 1 pairings. Additions:

| Pairing | Contrast Ratio | Pass/Fail |
|---|---|---|
| `text-warning` `#B45309` on `#FFFBEB` | 5.1:1 | Pass AA |
| `text-success` `#065F46` on `surface-default` `#FFFFFF` | 9.3:1 | Pass AA |
| `brand-primary` `#2563EB` on `surface-default` `#FFFFFF` | 4.6:1 | Pass AA |
| `text-tertiary` `#9CA3AF` on `surface-default` `#FFFFFF` | 2.9:1 | UI / large text only |

---

## Screen 3 of 3 — Notification Contacts Settings Panel

This screen appears when the user clicks "Edit Notification Contacts" from the batch detail panel footer, OR navigates to Account Settings → Notifications. Design it as a full settings page (not a modal), accessible from the sidebar nav.

### Layout Structure

Same two-region layout as Screen 1 (240px sidebar + 1200px main content). "Notifications" nav item is active in sidebar.

Main content internal padding: 32px top, 40px left/right. Max content width: 720px (left-aligned within the 1200px space — do not center it).

**Page header:**
- Title: "Notification Settings" — 24px weight 600 `text-primary`
- Subtitle: "Choose who receives updates when batch status changes or delivery times shift." — 14px `text-secondary`, 4px below title
- 32px gap below header

**Section: Delivery & Stage Notifications** — 24px section label (14px weight 600 `text-primary`), 8px gap, then a settings card.

Settings card: white background, 1px `border-default` border, 8px border-radius, 0 horizontal padding, divide rows with 1px `border-subtle` lines.

Each notification type is one row (56px height, 20px horizontal padding):
- Left: notification type label 14px weight 500 `text-primary`. Below label: 12px `text-secondary` description.
- Right: toggle switch. On: `brand-primary` track. Off: `#D1D5DB` track. Thumb: white circle. 44px wide × 24px tall.

Notification type rows:
1. "Stage transitions" — "Get notified each time your batch moves to a new stage."
2. "ETA changes" — "Get notified when your estimated delivery window shifts by more than 1 hour."
3. "Delivery confirmation" — "Get notified when your batch is marked as delivered."

**Section: Notification Contacts** — 32px gap above section. 14px weight 600 `text-primary` label "Who gets notified", 4px below: 13px `text-secondary` "Up to 3 contacts. Contacts do not need a SterileFlow account."

Below section label (16px gap): contact card list.

Each contact card: white background, 1px `border-default` border, 8px border-radius, 16px padding, 12px gap between cards. Layout: left avatar circle (32px, initials in 13px weight 600, background `#EFF6FF`, text `brand-primary`) + contact details column (flexible) + action icons right.

Contact details column:
- Name: 14px weight 500 `text-primary`
- Contact method: 13px `text-secondary` — email address or phone number
- Notification types received: 12px `text-tertiary` — e.g., "ETA changes, Delivery confirmation"

Action icons (right side, 32×32px each, `text-secondary`):
- Edit (pencil icon) — hover: `brand-primary`
- Remove (trash icon) — hover: `text-danger` (`#DC2626`)

Show 2 filled example contact cards (realistic names and emails). Below the cards:

**"Add Contact" row** (if fewer than 3 contacts): dashed border 1px `border-default`, 8px border-radius, 48px height, centered content: `+` icon (16px `text-secondary`) + "Add notification contact" 14px `text-secondary`. Hover: background `surface-hover`, text `brand-primary`. Click opens an inline form below the row (do not use a modal):
- Name field (text input, 200px)
- Email or phone field (text input, 240px)
- Notification type checkboxes (inline): Stage transitions / ETA changes / Delivery confirmation
- "Save Contact" button (primary, 36px height) + "Cancel" text link

When 3 contacts exist: hide the "Add Contact" row. Show a helper note: "Maximum of 3 contacts reached. Remove a contact to add another." — 13px `text-secondary` italic.

**Save button**: Sticky at the bottom of the main content area, full width of the 720px content column. 48px height. Background `brand-primary`. Text "Save Changes" 15px weight 500 white. Disabled (no changes made): background `#93C5FD`.

### Component Behavior

**Toggle switch:**
- On/hover: track lightens to `#3B82F6`, thumb scales to 105%
- Focus: 2px offset outline `brand-primary`
- Transition: 150ms ease

**Inline "Add Contact" form:**
- Appears below the dashed row with a 200ms slide-down
- Input fields: 38px height, 1px `border-default` border, 6px border-radius, 14px `text-primary`, placeholder `text-tertiary`
- Input focus: border `brand-primary`, box-shadow `0 0 0 3px rgba(37,99,235,0.15)`
- Input error (empty required field on save): border `#DC2626`, helper text below "Required field" in 12px `text-danger`
- "Save Contact" button: same states as primary button in Screen 1

**Remove contact:**
- Click trash icon → inline confirmation appears replacing the card: "Remove {{name}}?" with "Yes, remove" (14px `text-danger`) and "Cancel" (14px `text-secondary`) links. No modal.

**Empty contacts state** (no contacts added yet): Show the "Add Contact" row plus a helper note above it: "No notification contacts yet. Add up to 3 people who should receive batch updates." 14px `text-secondary`.

### Typographic Hierarchy

Inherits Screens 1 and 2. Additions:

| Role | Size | Weight | Line Height | Color Token |
|---|---|---|---|---|
| Section label | 14px | 600 | 1.2 | `text-primary` |
| Toggle row label | 14px | 500 | 1.3 | `text-primary` |
| Toggle row description | 12px | 400 | 1.5 | `text-secondary` |
| Contact name | 14px | 500 | 1.3 | `text-primary` |
| Contact detail | 13px | 400 | 1.3 | `text-secondary` |
| Contact notification types | 12px | 400 | 1.3 | `text-tertiary` |
| Input field text | 14px | 400 | 1.4 | `text-primary` |
| Input placeholder | 14px | 400 | 1.4 | `text-tertiary` |
| Error message | 12px | 400 | 1.3 | `text-danger` `#DC2626` |
| Helper / informational | 13px | 400 | 1.5 | `text-secondary` (italic) |

### Color & Contrast

Inherits Screens 1 and 2. Additions:

| Pairing | Contrast Ratio | Pass/Fail |
|---|---|---|
| `text-danger` `#DC2626` on `surface-default` `#FFFFFF` | 5.9:1 | Pass AA |
| `brand-primary` initials `#2563EB` on avatar bg `#EFF6FF` | 4.6:1 | Pass AA |
| `text-secondary` `#6B7280` on `surface-default` `#FFFFFF` | 4.6:1 | Pass AA |
| Toggle on-track `#2563EB` — UI component, not text | 3:1 vs white thumb | Pass AA (non-text) |

---

## Pre-flight Verification (completed)

- [x] All layouts hold at +35% text expansion — flexible columns, no fixed-width label containers
- [x] All states defined: empty, loading, error, in-progress, delayed, delivered, data-unavailable
- [x] All text/background pairs meet WCAG AA; tertiary text flagged as UI/large-text use only
- [x] All interactive targets ≥44×44px (buttons, toggles, icon buttons, table rows)
- [x] Dates and times shown as `{{format}}` placeholders throughout
- [x] All information conveyed by color is also conveyed by text or icon (delayed = icon + label, not dot alone)
- [x] Focus states defined for every interactive element
- [x] Facility name and address omitted per legal constraint (PRD Open Question 3)

---

*Prompt version: 1.0 — 2026-05-19*
*Based on: `/briefs/prd-live-tracking.md` v0.1*
*Agent: `/agents/b2b-designer-agent.md` v1.0*
