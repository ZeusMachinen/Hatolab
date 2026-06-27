# Hatolab — UI Design Direction

**Status**: Pre-implementation, design direction only.
**Audience**: Product owner, frontend engineers, design reviewers.
**Last updated**: 2026-06-27

This document defines how Hatolab should *look and feel* before any React component is written. It locks the visual direction, the layout system, the animal module UX, and the rules for the genealogy tree, dashboard, and iconography. It is the source of truth for "is this on-brand" questions during MVP.

---

## 1. Design thesis — product feel

Hatolab is a **modern operational agro** product. It is **serious and professional**, not playful, not minimal, not a SaaS landing page. The interface must feel like a tool an operator opens at 5:30 AM in a barn with one hand on a phone and hay in the other — and that an investor trusts to settle a four-party compañía at the end of the month.

### Three sentences the design must honor

1. **The photo is the protagonist.** Identification is the operator's primary task. Text is the supporting cast.
2. **Density is a feature, not clutter.** Real livestock operators work from a list of 200 animals, not a gallery of 8. Cards and tables must be scannable, not decorative.
3. **Daily operations beat investor demos.** No glossy, shallow dashboards. Every screen must answer a question a farmer or investor actually has today.

### What we are NOT

| Not this | Why |
|---|---|
| Linear / Vercel / Stripe-minimal | We are not a developer tool. We carry photos, weights, costs, history — minimalism hides the data. |
| Agricultural decorative (sunflowers, fences, green gradients) | We are a serious financial-operational system that happens to be about animals. |
| Bootstrap / jQuery legacy look | The legacy app was that. Hatolab is a rebuild, not a reskin. |
| Card-only / kanban-everything | Some work (rankings, transfers, bulk operations) is intrinsically tabular. |

### Visual anchors

| Anchor | Meaning |
|---|---|
| **Dark, not black** | Use deep elevated surfaces, not pure `#000`. Dark mode is the *primary*, not a theme variant. |
| **Color carries meaning, never decoration** | Green = growth/active, amber = due/attention, red = risk/loss, neutral = inactive. Always paired with a label, never alone. |
| **Solid where it matters, line where it does not** | Solid icons for primary actions, status, KPIs, alerts. Line icons for nav and secondary controls. |
| **Photography > illustration** | Real animal photos carry identity. No cartoon cows, no stylized clipart. |

---

## 2. Theme strategy

### Dark-first, light as a setting

| Mode | Role | Effort |
|---|---|---|
| **Dark** | Primary, default for new users, designed first. | First-class design and QA pass. |
| **Light** | Optional, available in user settings. | Same token system, different surface mapping. Ship after dark is stable. |

### Why dark-first

1. Operators in tropical livestock regions work **before sunrise and after sunset** — outdoor and barn lighting makes light-mode UIs unreadable.
2. Light reflected off a tablet screen in a barn washes out white surfaces.
3. Color-coded badges (sex, status, alerts) read more reliably on dark surfaces with controlled saturation.

### Rules for both modes

| Rule | Detail |
|---|---|
| **No pure black, no pure white** | Dark surfaces use elevated neutral palette (e.g. `oklch(0.18)` range, not `#000`). Light surfaces use off-white, not `#fff`. |
| **Same token names** | A token like `--surface-card` resolves to a near-black in dark, near-white in light. Components never hardcode a value. |
| **Contrast minimums** | All text must hit WCAG AA against its background. Critical text (KPI numbers, animal names) targets AAA. |
| **Mode toggle is global, not per-screen** | One setting, persisted per user, no per-page overrides. |
| **Charts and photos adapt** | Charts use mode-aware palette; animal photos are not inverted or filtered. |

### Detection

- `prefers-color-scheme` respected on first visit.
- User choice stored in `users.preferences.theme` (`dark` | `light` | `system`).
- Default for new users: `dark`.

---

## 3. Color and semantic token direction

Hatolab uses a **token-based system**, not raw hex. Tokens are consumed by Tailwind/CSS and React components. The token names below are the contract; the actual palette gets tuned during component implementation.

### Brand

| Token | Role | Direction |
|---|---|---|
| `--brand-primary` | Primary actions, active links, focused controls. | Deep agro green family. Serious, not lime. |
| `--brand-primary-hover` | Hover/pressed state. | Slightly lighter, same hue. |
| `--brand-primary-contrast` | Text/icons on brand surfaces. | High contrast neutral. |

**Direction, not final value:** something in the family of `oklch(0.45 0.10 155)` (deep, slightly desaturated green). Validate in dark and light.

### Semantic palette

| Token | Meaning | Where it appears |
|---|---|---|
| `--semantic-success` | Active, healthy, growth, paid. | Active animal badge, positive delta, paid invoice. |
| `--semantic-warning` | Attention needed soon. | Vaccination due, pregnancy near term, low stock. |
| `--semantic-danger` | Risk, loss, overdue, deceased. | Deceased badge, overdue cost, settlement blocked. |
| `--semantic-info` | Informational, neutral-positive. | Tips, secondary hints, neutral badges. |
| `--semantic-neutral` | Inactive, archived, not-set. | Archived status, unknown sex, draft state. |

Every semantic token has a `-bg` and `-fg` companion. Components use the pair, never the raw value.

### Status-to-color mapping (canonical)

| Status | Token | Label color |
|---|---|---|
| `active` | success | success-fg |
| `sold` | neutral | neutral-fg |
| `deceased` | danger | danger-fg |
| `transferred_out` | info | info-fg |
| `pregnant` | success | success-fg |
| `open` (reproductive) | info | info-fg |
| `lactating` | success | success-fg |
| `fattening` | warning | warning-fg |
| `null` / unknown | neutral | neutral-fg |

### Sex and species markers

| Marker | Color rule |
|---|---|
| Sex (male / female) | Distinct hues, both accessible on dark and light. Never rely on icon shape alone — color + icon + initial all present. |
| Species (bovino / bufalino) | Subtle, secondary color. Not loud. A small icon + label is enough. |

### Surfaces (dark mode direction)

| Token | Role |
|---|---|
| `--surface-base` | App background. |
| `--surface-raised` | Cards, panels. |
| `--surface-elevated` | Modals, popovers. |
| `--surface-sunken` | Inputs, table headers, code. |
| `--border-subtle` | Card and table dividers. |
| `--border-strong` | Focused, active, selected. |

Light mode mirrors this hierarchy with inverted luminance.

### Data viz palette

Charts need a **categorical palette** for series (Hato comparison, cost breakdown) and a **sequential palette** for heatmaps and ranges. Both must pass colorblind-safe checks. Lock the palette once and reuse — no per-chart invention.

---

## 4. Layout system

### App shell

```
┌──────────────────────────────────────────────────────────────────┐
│  Top bar: org switcher · global search · notifications · user   │
├────────────┬─────────────────────────────────────────────────────┤
│            │                                                     │
│  Sidebar   │   Main content                                      │
│  (nav)     │   (per-route layout)                                │
│            │                                                     │
│            │                                                     │
│            │                                                     │
└────────────┴─────────────────────────────────────────────────────┘
```

| Region | Behavior |
|---|---|
| **Top bar** | Fixed height (e.g. 56px). Holds: org switcher, global search (Cmd-K), notifications, user menu. Always present. |
| **Sidebar** | Persistent on desktop, collapsible to icons, drawer on mobile. Default expanded, user preference persisted. |
| **Main** | Scrolls independently. Max content width 1440px, centered. |

### Sidebar navigation (MVP)

| Group | Items |
|---|---|
| **Operate** | Dashboard, Animals, Hatos, Transfers |
| **Economy** | Compañías, Reports |
| **System** | Settings, Members (when implemented) |

Reproduction and Health are deferred to Phase 2 — when added, they get a logical home without restructuring the shell.

### Dashboard layout

```
┌─────────────────────────────────────────────────────────────┐
│  KPI strip: 4–6 large numbers (active animals, value, ...)  │
├─────────────────────────────────────────────────────────────┤
│  Two-column row: Hato breakdown | Recent activity           │
├─────────────────────────────────────────────────────────────┤
│  Charts row: weight evolution | cost breakdown              │
├─────────────────────────────────────────────────────────────┤
│  Rankings: top IVM cows | top bulls | alerts                │
└─────────────────────────────────────────────────────────────┘
```

- KPI strip is **glanceable** — read the business in 5 seconds.
- Cards and charts below carry the detail.
- No infinite scroll on dashboard. Paginated, fixed-height sections.

### Detail page layout (animal, compañía, etc.)

```
┌─────────────────────────────────────────────────────────────┐
│  Sticky header: photo · name · key stats · quick actions     │
├─────────────────────────────────────────────────────────────┤
│  Tabs: General · Owners · Hato · Weights · Health ·          │
│        Reproduction · Costs · History · Reports              │
├─────────────────────────────────────────────────────────────┤
│  Tab content (full-width, scrollable)                        │
└─────────────────────────────────────────────────────────────┘
```

| Element | Behavior |
|---|---|
| Sticky header | Stays visible while scrolling tabs. Carries the photo, name, species, sex, age, status, and primary quick actions. |
| Tabs | Horizontal, scroll on overflow. Active tab is underlined and brand-colored. URL reflects the active tab (`/animals/123#weights`). |
| Tab content | Full width within the main column. Internal cards can be split. |

---

## 5. Animal module UX

The animal module is the most-used surface in the system. It must work in three modes:

1. **Browse** — see all animals in a Hato or org.
2. **Identify** — find one animal fast (search, filter, scan).
3. **Act** — open an animal and do something (transfer, log weight, register treatment, salida).

### List page: dual view (cards / list)

A view toggle at the top-right of the list page switches between **Card view** and **List/Table view**. The choice is persisted per user.

#### Card view

The card is **photo-led**. Hierarchy from top to bottom:

```
┌─────────────────────────────┐
│                             │
│       ANIMAL PHOTO          │  ← protagonist, 4:3 or 1:1
│                             │
├─────────────────────────────┤
│  ♂  M-0042  · BOVINO        │  ← sex icon + ID + species
│  "Tornado"                  │  ← name (large, bold)
│  [active] [pregnant]        │  ← status badges
├─────────────────────────────┤
│  [Hato] [Tree] [Salida →]   │  ← quick actions
└─────────────────────────────┘
```

| Card element | Rule |
|---|---|
| Photo | Always present. If no photo, a clean placeholder (silhouette, not a question mark). |
| Sex icon | Always paired with color and initial. Never color alone. |
| Identification | Internal ID (e.g. `M-0042`) always visible — operators reference IDs more than names. |
| Name | Bold, large. Quoted or italic for the legacy feel is fine. |
| Status badges | Max 2 visible on the card. Overflow to a `+N` chip. |
| Quick actions | **Three fixed actions on every card:** Transfer to Hato, Genealogical Tree, Salida. Salida is always the rightmost, marked with `→` to signal it leaves the inventory. |

Card sizing: 3–4 per row on desktop, 2 on tablet, 1 on mobile.

#### List/Table view

Dense, scannable, sortable, filterable. The legacy list UX is the validated model.

| Column (default) | Sortable | Notes |
|---|---|---|
| Photo (thumb) | No | Small, 32px. |
| ID | Yes | |
| Name | Yes | |
| Sex | Yes | Icon + text. |
| Species | Yes | |
| Hato | Yes | |
| Status | Yes | Badge. |
| Reproductive status | Yes | Badge, hide column if `null`. |
| Last weight | Yes | Date + kg. |
| Age | Yes | Calculated from `birth_date`. |
| Quick actions | No | Three-icon row matching the card actions. |

Filters: Hato, sex, species, status, reproductive status, age range, last-weight range, has-compañía (yes/no). Saved filters as a user-scoped feature.

### Animal detail page

Sections, in tab order:

| Tab | Content |
|---|---|
| **General** | Photo (large), name, ID, species, sex, birth date, entry date, entry origin, stage, age, internal notes. |
| **Owners / Compañía** | Current `animal_ownerships` rows, representative marked, current Compañía if any, history of ownership changes. |
| **Hato** | Current Hato, transfer history (`hato_transfers` log). |
| **Weights** | Weight event log, growth chart, latest vs entry comparison. |
| **Health / Treatments** | Treatment event log, vaccination history, allocated vet cost, next vaccination due. (Phase 2 data, but UI exists.) |
| **Reproduction** | Heat, service, pregnancy, birth events. (Phase 2.) |
| **Costs** | Per-animal allocated costs: medicine, vet, transport, operational. Breakdown by category. |
| **History** | Full audit log of changes scoped to this animal. |
| **Reports / Export** | Per-animal PDF report, single-row export, genealogy PDF. |

The **sticky header** on the detail page carries: photo, name, ID, sex/species, status badge, and the three quick actions. Quick actions are the same as the card: Transfer, Tree, Salida.

### Quick action: Salida (guarded flow)

Salida is **not** a single button. It is a multi-step wizard because it affects inventory, ownership, agreements, projections, and reports.

| Step | Purpose |
|---|---|
| 1. **Reason** | Sold, deceased, transferred out, other. |
| 2. **Details** | Date, value (if sold), buyer (if sold), notes (if deceased). |
| 3. **Compañía impact** | Show open agreements affected, projected settlement preview, confirmation that offspring allocations will be recalculated. |
| 4. **Review** | Full summary of side effects. Checkbox: "I understand this updates the inventory and projections." |
| 5. **Confirm** | Final button. Disabled until checkbox is checked. |

Salida is reversible only by an explicit "undo" within 24h (a reactivation flow), not by a single click. This protects against accidental removals that would cascade through reports.

---

## 6. Genealogy tree UX

The genealogy tree is a **visual family hierarchy**, not a simple parent list. Operators use it to evaluate bloodlines, inbreeding, and bull performance.

### Capabilities

| Capability | Detail |
|---|---|
| **All related levels** | Parents, grandparents, great-grandparents, siblings (shared parent), offspring, grandchildren. |
| **Depth control** | User picks 2, 3, 4, or unlimited generations up and down. |
| **Zoom** | Pinch on touch, wheel on desktop. Min/max bounds. |
| **Pan** | Click-and-drag background. Constrained to bounding box. |
| **Expand / collapse** | Per-node: collapse a subtree, expand hidden levels. Persist within session. |
| **Click to open** | Clicking any animal node opens its detail page in a new tab or side drawer. |
| **Search / jump** | Search bar that highlights and centers an animal in the tree. |

### Visual model

- **Root** is the focal animal, centered.
- **Ancestors** go up, **descendants** go down.
- Each node is a small card: photo thumb, ID, sex icon, status badge, name on hover.
- Lines connect parents to children. **Sex-coded** (e.g. solid line for father, dashed for mother, dotted for unknown).

### Indicators

| Indicator | Meaning |
|---|---|
| `?` placeholder | Parent unknown (not recorded). |
| Faded node | Deceased or sold — still in the tree, dimmed. |
| Sex + status badges | On every node, accessible on dark and light. |
| Inbreeding warning | A subtle outline on animals whose parents share an ancestor within the visible tree. Not a hard block — a flag. |

### Empty / partial data

- Missing parents render as `?` placeholders connected by a dotted line. The line ends in an empty box, not a 404.
- Animals with no recorded lineage show a calm empty state: "No genealogy recorded yet. Add parents to start."

### Performance

- Render the full tree using **Canvas or SVG with virtualization** — naive DOM trees break above ~200 nodes.
- Initial load shows 2 generations, then lazy-expands.

---

## 7. Dashboard / analytics UX

The dashboard answers **"how is my operation doing right now?"** — not "show me every chart I have."

### KPI strip (top, 4–6 tiles)

| Tile | Example |
|---|---|
| Active animals | Count + delta vs last month. |
| Active compañía value | Sum of entry values + projected growth. |
| Expected births (90d) | Count from pregnancy diagnoses. |
| Open alerts | Vaccinations due, low stock, overdue costs. |
| Settled this month | Count + total profit. |
| New animals (30d) | Entry count. |

Each tile: large number, label, delta with up/down indicator, optional sparkline.

### Card sections

| Section | Content |
|---|---|
| **Hato breakdown** | Card per Hato: animal count, average weight, value. Click → Hato detail. |
| **Recent activity** | Feed of last 10–20 events: transfers, treatments, settlements, weight logs. |
| **Top performers** | Top 5 by IVM, top 5 bulls, with invert toggle. |
| **Alerts** | Actionable list: vaccination due, low medicine stock, overdue cost approval. |

### Charts

| Chart | Use | Library direction |
|---|---|---|
| Weight evolution (line) | Per animal or per Hato over time. | Recharts or Visx. |
| Cost breakdown (donut/bar) | Per Hato, per category. | Recharts. |
| Hato comparison (bar) | Side-by-side metrics across Hatos. | Recharts. |
| Growth curve (line + projection) | Actual + projected weight, with confidence band. | Recharts. |

All charts: legend, tooltip on hover, mode-aware palette, accessible data table fallback (`<table>` rendered from the same data).

### Rankings

| Ranking | Direction |
|---|---|
| **IVM** (maternal value index) | Females with reproductive history. |
| **IVM-P** (provisional) | Females without births yet. |
| **Bull scorecard** | Reproductive + offspring indicators. |
| **EPD-style comparison** | Expected Progeny Difference against Hato average. |
| **A/B/C groups** | Grouped ranking so animals are not compared across incompatible stages. |
| **Invert ranking** | Toggle: best first / worst first. |

Rankings are **explainable**: clicking a score shows the components, weights, and source evidence. The dashboard shows the top of the ranking; the detail page shows the explanation.

### Badges

Badges appear on cards, lists, and detail headers. They are the at-a-glance status language.

| Badge type | Example |
|---|---|
| Status | `active`, `sold`, `deceased`, `transferred_out` |
| Reproductive | `pregnant`, `open`, `lactating`, `fattening` |
| Health | `vaccination due`, `treatment pending` |
| Compañía | `in compañía`, `representative` |
| Lineage | `inbreeding flag` |

Every badge: text + color + (optional) icon. Never color alone.

---

## 8. Iconography rules

Icons are part of the UI language, not decoration. Hatolab uses **two icon families** with a clear role split.

| Family | Style | Use |
|---|---|---|
| **Line icons** | 1.5–2px stroke, rounded joins. | Sidebar nav, secondary actions, table actions, form field adornments. |
| **Solid icons** | Filled, no stroke. | Primary actions (Save, Confirm), status, KPIs, alerts, badges. |

### Library direction

- **Primary set**: Lucide or Tabler (line). Both are MIT, both have solid variants.
- **Solid variants**: phosphor-fill or heroicons-solid. Use the same metaphor across the system (e.g. "transfer" is always a right-arrow into a box, never three different icons).

### Rules

| Rule | Detail |
|---|---|
| **No cartoon icons** | No smiley faces, no hand-drawn lines, no flat-color illustrated mascots. |
| **Consistent weight** | Pick one stroke weight for all line icons. No mixing 1px and 2px in the same surface. |
| **Same metaphor everywhere** | "Salida" is always the same icon. Don't redraw it per page. |
| **Size scale** | 16 (inline), 20 (table row), 24 (button), 32 (KPI), 48 (empty state). |
| **Color follows token** | Icons inherit `currentColor` and pick up semantic color from the parent (badge, button). No hardcoded fills. |
| **Icon + label for primary actions** | Primary actions always show a label. Icon-only is reserved for compact table rows and repeated actions. |

### Iconography for status

| Status | Icon metaphor |
|---|---|
| Active | Filled check or filled circle. |
| Sold | Tag or receipt. |
| Deceased | Filled cross in a circle. |
| Pregnant | Filled heart or stylized fetus. |
| Vaccination due | Filled syringe. |
| Inbreeding flag | Filled warning triangle. |
| Representative | Filled star. |

Lock the metaphor library once. Reuse it on cards, lists, badges, and detail headers.

---

## 9. Accessibility and field usability

Hatolab is used **in the field, in bright sun, with gloves, on bad networks, by tired people**. Accessibility is not a checklist — it is a survival requirement.

### Contrast and readability

| Rule | Target |
|---|---|
| Text contrast | WCAG AA minimum, AAA for KPI numbers and animal names. |
| Badge contrast | Badge text against badge background: AA at minimum. |
| Icon contrast | Icons against background: AA. |
| Focus ring | Visible 2px brand-colored ring on every focusable element. Never remove the default without replacement. |

### Touch and target size

| Surface | Minimum target |
|---|---|
| Field mode (mobile) | 44×44 CSS px for every interactive element. |
| Desktop | 32×32 acceptable for dense table actions. |

### Field mode

A **field mode** toggle boosts the UI for outdoor use:

- Larger base font (e.g. 17–18px).
- Higher contrast (boosted surface contrast).
- Larger touch targets.
- Simplified layouts (single column).
- Persistent offline indicator if the connection drops.

Toggle lives in user settings, persists per device.

### Glanceability

The most important information on every screen must be **visible without scrolling** and **readable in 3 seconds**. Specific rules:

- **Animal card**: photo + name + status visible above the fold.
- **Animal detail header**: photo, name, status, three quick actions visible without scrolling.
- **Dashboard KPI strip**: all 4–6 tiles visible at once on a 13" laptop.
- **List view**: at least 6 rows visible without scrolling on desktop.

### Color independence

| Rule | Detail |
|---|---|
| Status is never color alone. | Always paired with text and (usually) an icon. |
| Sex is never color alone. | Always paired with icon and initial. |
| Charts must have patterns or labels. | Don't rely on hue to distinguish series. |
| Form errors must have text. | Color + icon + descriptive message. |

### Motion and feedback

- Reduced motion: respect `prefers-reduced-motion`. Disable non-essential transitions.
- Action feedback: every destructive or significant action gets a confirmation or a toast.
- Loading: skeletons, not spinners, for content. Spinners only for unknown-duration actions.

### Keyboard and assistive tech

- Full keyboard navigation. Logical tab order. Skip links for sidebar and tabs.
- ARIA roles on custom components (dialog, listbox, tab, tree).
- Screen reader labels for icon-only buttons.
- Form fields with associated labels, not placeholder-as-label.

### Network and offline

- Optimistic UI for safe actions (mark as done, then sync).
- Clear "saving" / "saved" / "offline" state on every form.
- Read-only mode when offline, with a banner explaining why writes are paused.

---

## 10. Component inventory for initial implementation

The first React build targets the components below. This is the **MVP component catalog**, not a full design system.

### App shell

| Component | Purpose |
|---|---|
| `AppShell` | Layout wrapper with top bar + sidebar + main slot. |
| `TopBar` | Org switcher, global search, notifications, user menu. |
| `Sidebar` | Primary nav, collapsible to icons, drawer on mobile. |
| `Breadcrumbs` | Path-aware, clickable. |

### Data display

| Component | Purpose |
|---|---|
| `Card` | Generic elevated surface with optional header/footer. |
| `Stat` | KPI tile: number, label, delta, optional sparkline. |
| `Badge` | Status, reproductive, health, Compañía, lineage. |
| `Avatar` | Animal photo or placeholder. |
| `KeyValueList` | Label/value rows for detail panels. |
| `EmptyState` | Icon + headline + description + optional action. |
| `DataTable` | Sortable, filterable, paginated, column visibility. |
| `Timeline` | Chronological event list (history tab, recent activity). |

### Animal module

| Component | Purpose |
|---|---|
| `AnimalCard` | Card-view row. Photo-led, quick actions. |
| `AnimalListItem` | Compact row for the table view. |
| `AnimalDetailHeader` | Sticky photo + name + stats + quick actions. |
| `AnimalTabs` | Tab group for the detail page. |
| `QuickActionsMenu` | Transfer, Tree, Salida — used on cards and detail. |
| `SalidaWizard` | 5-step guarded flow. |
| `TransferDialog` | From-Hato, to-Hato, reason, date. |

### Genealogy

| Component | Purpose |
|---|---|
| `GenealogyTree` | Canvas/SVG tree with pan/zoom/depth controls. |
| `TreeNode` | Single animal card node. |
| `TreeControls` | Depth picker, expand/collapse all, search. |

### Forms and inputs

| Component | Purpose |
|---|---|
| `Input`, `Select`, `Textarea`, `Checkbox`, `Radio`, `Switch` | Primitives, dark/light aware. |
| `DatePicker`, `NumberInput` | Domain-friendly (date, decimal kg). |
| `Form` | Wrapper with validation, error display. |
| `SearchInput` | Used in tables and tree. |

### Feedback

| Component | Purpose |
|---|---|
| `Modal` | Centered, focus-trapped, dismissible. |
| `Drawer` | Side sheet for non-blocking detail. |
| `Toast` | Transient feedback (saved, error, info). |
| `ConfirmDialog` | Destructive action guard. |
| `Skeleton` | Loading placeholder matching final content. |

### Dashboard

| Component | Purpose |
|---|---|
| `KPIStrip` | Row of `Stat` tiles. |
| `ChartCard` | Wrapper for line/bar/donut with title, legend, tooltip. |
| `RankingList` | Top-N list with invert toggle, click-through to detail. |
| `ActivityFeed` | Recent events list. |
| `AlertsList` | Actionable items with quick action buttons. |

### Utilities

| Component | Purpose |
|---|---|
| `PermissionGate` | Hide or disable based on user role. |
| `OfflineBanner` | Persistent banner when network drops. |
| `ErrorBoundary` | Catch and recover per-route. |
| `ThemeProvider` | Dark/light context, `prefers-color-scheme` detection. |

---

## 11. Reuse from legacy UI — concept vs. redesign

The legacy Control-Inventario app is a **domain reference**, not a visual one. Visually, we rebuild. Conceptually, several ideas are validated and worth carrying forward.

### Reuse conceptually (rebuild in React)

| Concept from legacy | Why reuse | What to redesign |
|---|---|---|
| **Animal card** as a unit of identity. | Operators think in cards, not rows. | Rebuild with photo-led hierarchy, badges, quick actions. |
| **Animal list** as a dense scannable table. | 200+ animals at a glance is a real use case. | Rebuild with modern DataTable, sort, filter, saved views. |
| **Reproduction state machine** (celo → servicio → gestación → parto). | Validated 4-table domain logic. | Rebuild as a stateful module with proper transitions and event-driven projections. |
| **Filters as saved user filters**. | Real operators build the same 5 queries over and over. | Rebuild as typed query objects, not raw JSON. Add sharing within org. |
| **IVM / IVM-P** rankings. | Validated maternal value concept. | Rebuild as tested domain services with explainable components. |
| **Bull scorecard**. | Validated performance ranking. | Same — rebuild with stored formula version and evidence. |
| **A/B/C grouped rankings**. | Prevents unfair cross-stage comparison. | Rebuild as a first-class toggle, not a side filter. |
| **EPD-style comparison** against Hato average. | Familiar to livestock users. | Rebuild as a chart, not a number. |
| **Invert ranking toggle**. | Best-first vs worst-first is a real workflow. | Rebuild as a top-of-list control, persisted per user. |
| **Hato transfer log**. | Essential audit trail. | Rebuild as `hato_transfers` append-only log, surfaced in animal detail. |
| **Cost allocation pattern** (shared costs split across animals). | Real ops need this. | Rebuild with snapshots, retro recalculation, and explainable splits. |
| **Export/import** of nested data (animals + eventos + movimientos). | Practical for offline handoff and backup. | Rebuild with Laravel Excel + queue, integrity hashes, validation. |

### Redesign (do not reuse)

| Legacy artifact | Why it must go |
|---|---|
| Vanilla JS SPA shell. | Replace with React + TypeScript + React Router. |
| jQuery / Bootstrap look and feel. | Replace with Tailwind + Radix/shadcn. |
| PHP custom router. | Laravel has a real router. |
| Text-heavy animal rows with tiny thumbnails. | Photo must be the protagonist, not a 24px afterthought. |
| Manual recalculate buttons for Hato totals. | Source events trigger automatic projections. No recalculate button exists. |
| Hardcoded date/timezone. | Per-organization config. |
| In-place share overwrites. | Effective-dated ledger, never an `UPDATE`. |
| Raw PDO queries in controllers. | Eloquent, query builder, scoped queries. |
| Custom JWT helper. | Sanctum or a properly configured JWT package. |

### What changes visually (at a glance)

| Aspect | Legacy | Hatolab |
|---|---|---|
| Theme | Light, mixed. | Dark-first, optional light. |
| Animal card | Text-heavy, small thumb. | Photo-led, large, status-forward. |
| List density | Dense, but ugly. | Dense and scannable. |
| Quick actions | Hidden in menus. | Visible on every card and detail header. |
| Genealogy | Flat list of parents. | Visual family tree, depth control. |
| Salida | Single button. | 5-step guarded wizard. |
| Rankings | Numbers only. | Numbers + components + explainability. |
| Photos | Optional, small. | Protagonist, with placeholder when missing. |

---

## 12. Open decisions

These are decisions still open before component implementation starts. They need a call, not a guess.

| # | Decision | Options | Recommendation | Blocker? |
|---|---|---|---|---|
| 1 | **Final brand color** | Specific hex/oklch value. | Deep agro green, validated in dark and light. | No — direction is locked, value lands during token work. |
| 2 | **Light mode parity** | Ship alongside dark, or after. | After dark is stable. | No. |
| 3 | **Chart library** | Recharts, Visx, Tremor, ECharts. | Recharts for MVP, escape hatch if performance issues. | Soft — pick before dashboard build. |
| 4 | **Genealogy tree engine** | SVG (react-flow), Canvas (custom), D3. | react-flow for MVP, custom Canvas if it doesn't scale. | Soft — pick before genealogy build. |
| 5 | **Photo storage** | S3, DigitalOcean Spaces, local volume. | Spaces or S3 with signed URLs. | No — backend decision, but UI must handle upload + crop. |
| 6 | **i18n timing** | English-only at MVP, Spanish from day one, or both from day one. | English-only UI strings, copy externalized from day one, Spanish later. | No — copy externalization is the only hard requirement. |
| 7 | **Field mode** | Build now or defer. | Defer the toggle UI to Phase 2, but design all components to support it. | No. |
| 8 | **PWA / offline** | Build now or defer. | Defer. | No. |
| 9 | **Icon library lock** | Lucide vs Tabler. | Pick one before first component. | Soft. |
| 10 | **Animal placeholder image** | Silhouette, initials, neutral icon. | Silhouette per species/sex, with initial overlay. | No. |
| 11 | **Saved filter sharing** | Per user vs per org. | Per org, with creator attribution. | No. |
| 12 | **Detail tab order** | Reorder based on role? | Fixed order for MVP, role-based later. | No. |
| 13 | **Confetti / motion polish** | Allow subtle motion, none, or full polish. | Subtle, reduced-motion-safe. | No. |

---

## 13. Next implementation step

The design direction is locked enough to start building. The next concrete step is **token + shell**, in this order:

1. **Lock the design tokens.**
   - CSS variables for color, spacing, radius, type scale, shadows.
   - Tailwind config consumes the variables.
   - Theme provider handles dark/light switching.
2. **Build the app shell.**
   - `AppShell`, `TopBar`, `Sidebar`, breadcrumbs.
   - Dark-first, responsive, keyboard-navigable.
3. **Build the animal module (cards + list + detail).**
   - `AnimalCard`, `AnimalListItem`, `AnimalDetailHeader`, `AnimalTabs`.
   - Dual view toggle on the list page.
   - Quick actions wired to dialogs (Transfer, Salida wizard, Tree trigger).
4. **Stub the dashboard with KPI strip + one chart card.**
   - Static data first, real projections later.
5. **Stub the genealogy tree with one focal animal.**
   - Pick the engine (react-flow vs custom) during the stub.
6. **Lock the icon library and codify the metaphor map.**
   - Document the icon-for-status table, share it with the team.
7. **Run AutoSkills after the first component lands.**
   - Detect design / frontend skills that match the stack and apply if useful.

After the shell and animal module render end-to-end on a fixture dataset, the next step is the **real backend wiring** (Laravel API + projections) and then **dashboard real data**.

---

*This is a living document. Update it when design decisions land, when the legacy comparison shifts, or when a new module (reproduction, health) needs a section.*
