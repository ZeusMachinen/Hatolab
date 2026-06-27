# Hatolab — Product & Architecture Blueprint

**Status**: Initial draft, pre-MVP.  
**Audience**: Product owner, engineering team, stakeholders.  
**Last updated**: 2026-06-26

---

## 1. Product Direction

Hatolab is a **multi-organization livestock SaaS platform** for bovine and bufaline operations.  
It replaces the single-tenant Control-Inventario legacy app with a serious, server-deployable system that supports:

- **Multi-organization**: operators, investors, and administrators coexisting in a single deployment.
- **Partnership-first architecture**: the core economic unit is a *compañía* — an investment/raising agreement between an investor and an operator who share animal growth.
- **Subscriptions and payments**: integrated payment gateway from day one.
- **Fixed, reliable reporting**: exports, analytics, and PDFs that work consistently.
- **Global admin module**: platform-wide management, billing oversight, and compliance.

**Out of scope species**: Porcinos (pigs). Only bovinos and bufalinos are supported.

---

## 2. MVP Boundary

The minimum viable product must deliver the critical economic loop:

| Deliverable | Why it matters |
|---|---|
| User registration + authentication | Multi-organization foundation |
| Organization (tenant) creation | Operator and investor onboarding |
| Animal CRUD with Hatos (herds) | Core domain data |
| Compañía creation and lifecycle tracking | The economic engine — investment → raise → split profits |
| Basic animal transfers between Hatos | Operational tracking |
| Dashboard with KPIs | Operator/investor visibility |
| PDF/Excel export of animals and compañías | Fixed, reliable reporting |
| Role-based access: operator, investor, admin | Security boundary |
| Medicine stock + vaccination/treatment costing | Accurate per-animal cost accounting |

**Deferred beyond MVP**: reproduction flow, purchase lots, advanced analytics, payment gateway integration (gateway wiring — auth/organization infra comes first).

---

## 3. Core Domain Model

```
┌──────────────────────────────────────────────────────────────────┐
│                        HATOLAB DOMAIN                             │
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌───────────┐   │
│  │   User   │    │Organization│   │   Hato   │    │  Animal   │   │
│  │          │───→│ (tenant) │───→│  (herd)  │───→│           │   │
│  │ id       │    │          │    │          │    │ id        │   │
│  │ email    │    │ id       │    │ id       │    │ name      │   │
│  │ password │    │ name     │    │ name     │    │ species   │   │
│  │ role     │    │ owner_id │    │org_id    │    │ sex       │   │
│  └──────────┘    └──────────┘    └──────────┘    │ birth_date│   │
│       │                                        ─→│ hato_id   │   │
│       │                                       │  │ status    │   │
│       │    ┌──────────┐                       │  └───────────┘   │
│       │    │ UserRole │                       │       │          │
│       │    │ (pivot)  │                       │       │          │
│       └───→│ user_id  │                       │       ▼          │
│            │org_id    │              ┌────────┴──────────┐       │
│            │ role     │              │                   │       │
│            └──────────┘        ┌─────┴─────┐     ┌──────┴──────┐│
│                                │ Transfer  │     │ Compania   ││
│                                │(movement) │     │(agreement) ││
│                                ├───────────┤     ├─────────────┤│
│                                │ animal_id │     │ animal_id   ││
│                                │ from_hato │     │operator_uid ││
│                                │ to_hato   │     │ entry_weight││
│                                │ date      │     │ entry_value ││
│                                └───────────┘     │ status      ││
│                                                  └──────┬──────┘│
│                                                         │       │
│                                                  ┌──────┴──────┐│
│                                                  │Participants ││
│                                                  │ user|contact││
│                                                  │ share_pct   ││
│                                                  └─────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

### Entity summary

| Entity | Responsibility |
|---|---|
| **User** | Authentication identity. Has a global platform role (admin or user). |
| **Organization** | Multi-tenant boundary. Owns Hatos, animals, users, and investment agreements. |
| **UserRole** | Many-to-many pivot between User and Organization, with a role (owner, operator, investor, viewer). |
| **Hato** | A herd within an organization. Official domain/UI term replacing the legacy “rebaño” label. |
| **Animal** | Individual animal record. Species (bovino/bufalino), sex, stage, reproductive status, birth date, and entry date. |
| **AnimalOwnership** | Ledger of who holds economic rights over an animal. Each row is a stake held by either a direct owner (user/contact) or by a Compañía / investment agreement acting as a group owner. |
| **Transfer** | Movement of an animal between Hatos (within same organization). |
| **Investment Agreement / Compañía** | Raising agreement between one or more participants and a single operator. The Compañía can be the economic owner of an animal as a group, holding it on behalf of its participants. |
| **InvestmentParticipant** | A user or external contact who participates in a Compañía. Carries a role (operator or investor) and a `share_pct` of the agreement's economic rights. |
| **Contact** | External person or company recorded for ownership/participation when the party is not a platform user (no login, no email account). |

---

## 4. Compañía / Investment Agreement Model

This is the **economic core** of Hatolab. A *compañía* formalizes the relationship:

> One or more participants (investors) provide capital and share economic rights over an animal.  
> One operator raises the animal on their land.  
> Growth after the entry point is split among participants according to negotiated shares.  
> If the animal has offspring, ownership and growth of offspring are also split per the agreement.

### Compañía lifecycle

```
CREATED ──→ ACTIVE ──→ SETTLED ──→ CLOSED
             │                       
             └──→ (offspring tracking)  
```

**States**:
- **PENDING**: Agreement drafted but not yet active (optional pre-funding state).
- **ACTIVE**: Animal is being raised. Weight and value tracked.
- **SETTLED**: Animal sold or slaughtered. Profits calculated and pending distribution.
- **CLOSED**: Profits distributed. Archive-only.

### Data shape

| Field | Purpose |
|---|---|
| `animal_id` | The animal under investment |
| `organization_id` | Tenant boundary |
| `operator_user_id` | User who raises the animal (role: operator in this organization). Exactly one operator per Compañía. |
| `entry_weight_kg` | Baseline weight at agreement start |
| `entry_value` | Optional baseline monetary value at entry (price paid, if known) |
| `entry_price_per_kg` | Optional price-per-kg at entry, if known |
| `offspring_split_pct` | Default rule for how offspring ownership is divided across participants (per-offspring overrides live in `offspring_allocations`). |
| `exit_weight_kg` | Final weight at settlement |
| `exit_value` | Final sale value |
| `expenses_total` | Sum of attributable costs deducted before profit split |
| `net_profit` | Calculated: `exit_value - entry_value - expenses_total` |
| `status` | pending / active / settled / closed |
| `started_at` / `settled_at` / `closed_at` | Timestamps |

Investors and the growth/profit split live in `investment_participants` (see §4.5). `investor_return` / `operator_return` are derived per participant as `net_profit * (share_pct/100)`, not stored on the agreement.

### Offspring sub-model

When the invested animal produces offspring:
- Each offspring gets its own animal record.
- An `offspring_allocation` pivot records which compañía the offspring belongs to and the split (can differ from the parent's general growth split).
- Offspring growth is tracked independently.

### Entry date vs. birth date

Animal age and business entry are separate facts:

| Field | Meaning |
|---|---|
| `birth_date` | When the animal was born. Used for age, stage, and reproduction eligibility. |
| `entry_date` | When the animal entered the organization, Hato, or agreement. Used for inventory history, ownership baseline, and financial calculations. |

Example: an animal can be **9 months old** but enter the system **today**. Reports must never infer entry date from birth date.

Entry value and price-per-kg are optional. An animal can enter as a gift, inheritance, exchange, or unknown-value asset. The system should support total entry value only, price-per-kg only, both, or neither with a reason such as gift or unknown.

### Animal ownership — direct vs. group

Hatolab must track the owners of an animal independently from the operator who manages it. Ownership is expressed in one of two modes, and an animal can mix them on the same ledger:

- **Direct individual ownership** — one or more users/contacts hold stakes on the animal directly (e.g. an animal bought jointly by two partners, or one partner who took the animal as a gift).
- **Group / Compañía ownership** — the animal is economically owned by an investment agreement (compañía) acting as a group. The participants (users/contacts) behind that Compañía hold their share through the agreement, not on the animal directly.

A single animal can be split across both modes (e.g. 60% Compañía A, 40% user X). The Compañía itself is **not a person** — it has no email, no login, no user row. It is a vehicle for grouping participants; the people are the participants.

**`animal_ownerships` model** — what each row represents:

| Entity / Field | Purpose |
|---|---|
| `animal_ownerships` | Historical ledger of economic rights over an animal. Each row is a stake held by a direct owner OR by a Compañía. |
| `animal_id` | Animal being owned. |
| `owner_kind` | `individual` (a user/contact owns directly) or `agreement` (a Compañía owns as a group on behalf of its participants). |
| `owner_user_id` / `owner_contact_id` | Set when `owner_kind = individual`. The owner is always a user or an external contact. |
| `agreement_id` | Set when `owner_kind = agreement`. Points to the Compañía that holds this stake for its participants. |
| `ownership_pct` | Percentage of the animal held by this row. Across all current rows for an animal, must total 100%. |
| `is_representative` | Marks the single stakeholder who represents the ownership for this animal in operational and legal communication. When the holder is a Compañía, the representative is one of that Compañía's participants. |
| `effective_from` / `effective_to` | Ownership history window. |
| `source` | purchase, compañía agreement, transfer, offspring allocation, manual adjustment. |

**Concepts kept separate**:

1. **Operator** — who raises/manages the animal. A Compañía has exactly one operator.
2. **Owner** — a direct user/contact, or a Compañía acting on behalf of its participants. Lives on `animal_ownerships`.
3. **Participant** — a user/contact who is part of a Compañía. Each participant has a role and a `share_pct`. Lives on `investment_participants`.

**Rules**:

- Across the current rows of `animal_ownerships` for an animal, ownership percentages must total 100%, and exactly one row must be the representative.
- Across the rows of `investment_participants` for a Compañía, `share_pct` must total 100%, and exactly one row is the operator.
- An owner/participant identity is always a user or a contact — never a Compañía.

### Investment participants

A Compañía is a group vehicle, not a person. Every party with economic rights in the agreement is recorded as a participant, and participants are the ones the system actually knows how to identify (login, contact record).

| Entity / Field | Purpose |
|---|---|
| `investment_participants` | A user or external contact who participates in a Compañía. |
| `agreement_id` | The Compañía this participant belongs to. |
| `user_id` (nullable) / `contact_id` (nullable) | A participant is always a user or an external contact. Exactly one of the two is non-null. |
| `role` | `operator` (one per Compañía; matches `investment_agreements.operator_user_id`) or `investor`. |
| `share_pct` | This participant's share of the agreement's growth and profit. **Effective-dated** — a participant can hold multiple share rows over the life of the agreement; the currently effective share is the row where `effective_to IS NULL`. The sum of currently effective shares per Compañía must equal 100%. |
| `effective_from` / `effective_to` (nullable) | Share-history window. `effective_to IS NULL` marks the current share. Edits never overwrite (see §4.6). |
| `joined_at` / `left_at` (nullable) | Membership history window. Distinct from the share-history window: a participant can stay a member across many share changes. |

**Why a single operator row and N investors**: the operator must be a logged-in platform user to raise the animal, log weights, apply treatments, and settle the agreement. Investors can be users or external contacts (a partner who never logs in, a family member recorded as a contact, a company owner). One Compañía, one operator, any number of investors.

### Share history & edits

Participant shares are **editable, not immutable**. Because percentages drive money, offspring allocation, expenses, and settlement, edits must be auditable — silent overwrites are not acceptable.

**Edit pattern** (enforced in the service layer, not in raw SQL):

1. The service closes the current share row by setting `effective_to = change_date`.
2. The service opens a new row with the new `share_pct`, `effective_from = change_date`, and `effective_to = NULL`, plus an optional `change_reason`.
3. The service writes an `audit_logs` row (entity = `investment_participant`, action = `share_changed`, with before/after `share_pct` and `change_reason`).
4. The service dispatches a `ParticipantShareChanged` domain event so agreement projections, offspring split defaults, and historical profitability views recalculate automatically (see §6).

**Constraints**:

- The sum of **currently effective** shares per agreement (rows where `effective_to IS NULL`) must equal 100%.
- Historical rows are immutable: once a row is closed (`effective_to IS NOT NULL`), it cannot be edited.
- The operator role does not change on a share edit; only the percentage does. Operator rotation is a separate operation.
- Share history survives settlement: closed rows on a `settled` or `closed` agreement are still kept for legal traceability.
- Historical settlement reports read the share row whose `effective_from`/`effective_to` window covers the report's `as_of` date, so a later share edit never rewrites a past settlement.

**Profit distribution**: at settlement, each participant's `participant_return = net_profit * (share_pct / 100)`. The agreement's `net_profit` and `expenses_total` are the single source; the split is purely arithmetic against `share_pct`.

---

## 5. Health, Medicine Stock, and Cost Allocation

The legacy system did not model veterinary costs deeply enough. Hatolab must treat medicine and care as financial events, not just notes.

### Medicine stock model

| Entity / Field | Purpose |
|---|---|
| `medicines` | Product catalog: name, concentration, route, unit, default dosage rule. |
| `medicine_stock_batches` | Purchased stock batch: medicine, quantity/volume, total cost, expiration date. |
| `total_volume_ml` | Example: 500 ml bottle. |
| `purchase_total_cost` | Example: 150,000. |
| `cost_per_ml` | Calculated: `purchase_total_cost / total_volume_ml`. |
| `remaining_volume_ml` | Current available stock. |

Example: a 500 ml medicine bottle purchased for 150,000 has a calculated cost of 300 per ml. If one animal receives 8 ml, medicine cost is 2,400.

### Dose calculation

Treatments and vaccinations must record animal weight at the moment of care.

| Field | Purpose |
|---|---|
| `estimated_weight_kg` | Weight used to calculate dosage when exact weighing is unavailable. |
| `measured_weight_kg` | Optional real measured weight, if available. |
| `dose_per_kg` | Dosage rule registered in the medicine catalog or stock configuration. |
| `dose_applied_ml` | Final applied dose. Can be calculated, then manually adjusted. |
| `medicine_cost` | `dose_applied_ml * cost_per_ml` from the selected stock batch. |

Rule: every treatment record must store the weight used for dosage calculation, even if it was estimated. This preserves the decision made at the time.

### Veterinary and operational cost allocation

Some costs are shared across multiple animals and must be allocated fairly.

| Cost type | Allocation rule |
|---|---|
| Veterinarian visit | Divide visit cost across the animals attended, unless manually overridden. |
| Transport | Allocate to animal, Hato, compañía, or organization depending on the event. |
| Medicine | Allocate by actual ml/unit consumed per animal. |
| Other operational costs | Support category, date, amount, allocation target, and notes. |

Recommended entities:

| Entity | Responsibility |
|---|---|
| `veterinary_visits` | Visit-level record: veterinarian, date, total professional cost, notes. |
| `treatment_events` | Clinical event: vaccination, deworming, treatment, checkup. |
| `treatment_animals` | Per-animal application: animal, estimated/measured weight, dose, medicine cost, allocated vet cost. |
| `operational_costs` | Transport, labor, feed, supplies, and other costs with allocation target. |
| `cost_allocations` | Generic allocation ledger linking costs to animals, Hatos, investment agreements, or organizations. |

This cost model is required for reliable profitability by animal and by compañía.

---

## 6. Automatic Retroactive Calculations

Hatolab must not require manual “calculate” buttons for business totals. Any change to historical data should automatically update the affected projections, rankings, costs, and reports.

### Rule

When a source event changes, the system recalculates dependent data automatically and retroactively.

| Source event | Automatically recalculates |
|---|---|
| Animal entry, sale, death, transfer | Inventory, Hato totals, ownership exposure, dashboards. |
| Weight record or estimated treatment weight | Growth curves, dosage history, profitability projections. |
| Medicine stock purchase or correction | Cost-per-ml and affected treatment costs. |
| Treatment/vaccination event | Animal health cost, compañía expense allocation, reports. |
| Veterinary visit | Per-animal allocated cost and profitability. |
| Operational cost | Cost allocations by animal, Hato, compañía, or organization. |
| Reproduction event | Maternal ranking, offspring allocation, reproductive KPIs. |
| **Participant share change in `investment_participants`** | Agreement net profit per participant, projected investor/operator return, offspring split defaults, and any historical profitability view that reads the share row effective on its `as_of` date. |
| Historical correction | All dependent values from that date forward. |

### Implementation approach

- Store facts as immutable or append-only ledger/events whenever possible.
- Keep calculated values in projection tables for fast dashboards.
- Use domain events + queued jobs to refresh projections automatically.
- Mark affected projections as stale immediately, then recompute in the background.
- Reports should read from projections only after they are current, or show a clear “recalculating” state.
- **Participant share changes are append-only by design**: a new `investment_participants` row opens with a fresh `effective_from`, and the previous row is closed. Agreement projections at any past `as_of` date always read the share row whose `effective_from`/`effective_to` window covers that date, so historical reports stay stable across share edits.

This prevents the legacy problem where Hato/Rebaño payments or totals required manual recalculation.

---

## 7. Analytics and Ranking Model

Hatolab should preserve the useful analytics concepts from Control-Inventario, but rebuild them as explicit, tested calculation services.

### Ranking concepts to carry forward

| Concept | Purpose |
|---|---|
| `IVM` | Maternal Value Index for cows with reproductive history. |
| `IVM-P` | Provisional maternal index for females without births yet. |
| Bull scorecard | Bull performance ranking based on reproductive and offspring indicators. |
| EPD-style comparison | Expected Progeny Difference-inspired comparison against Hato averages. |
| Grouped ranking | A/B/C grouping so animals are not compared unfairly across incompatible reproductive stages. |
| Invert ranking | UX toggle to show best animals or worst animals first. |

### Calculation contract

Every ranking score should be explainable and reproducible:

- Store formula version.
- Store score components and weights.
- Store source evidence used by the calculation.
- Store calculated_at and affected date range.
- Recalculate automatically when source events change.

Analytics should never be just frontend sorting. The backend owns the calculation and the frontend displays the score, explanation, and ranking direction.

---

## 8. Roles and Permissions Proposal

Hatolab uses a **two-level role model**: global platform role + per-organization role.

### Global roles (platform-level, `users` table or pivot with null organization)

| Role | Permissions |
|---|---|
| **admin** | Full platform access. Manage any organization, users, billing, global settings. |
| **user** | Can belong to one or more organizations. Organization-level permissions govern access. |

### Per-organization roles (`user_roles` pivot)

| Role | Permissions |
|---|---|
| **owner** | Full organization access: CRUD Hatos, animals, compañías, users. Manage billing. |
| **operator** | Manage animals, Hatos, transfers, reproductive events, health records. View compañías where they are the operator. |
| **investor** | View animals and compañías where they are the investor. View dashboards and reports. Cannot modify operational data. |
| **viewer** | Read-only access to organization data. |

### Access control contract

```
Every API request must:
  1. Authenticate user (JWT).
  2. Identify target organization (from route param, subdomain, or header).
  3. Verify user has a role in that organization.
  4. Authorize action based on role + resource ownership.
```

---

## 9. Modules — Build Order

### Phase 1 — Platform Foundation (MVP weeks 1–4)

1. **Auth & User Management**: registration, login, JWT, refresh tokens, email verification.
2. **Organization CRUD**: create organization, invite users, assign roles.
3. **Role middleware**: enforce global + per-organization authorization.
4. **Animal + Hato CRUD**: basic animal management with Hato grouping.
5. **Compañía module**: create, track, settle investment agreements.
6. **Dashboard**: organization-level KPIs (active animals, active compañías, total weight, projected returns).
7. **Reports/Export**: CSV and PDF export of animals and compañías.

### Phase 2 — Operational Depth (weeks 5–8)

8. **Reproduction flow**: celo → servicio → diagnóstico de gestación → parto.
9. **Transfers & movements**: between-Hato animal transfers with audit trail.
10. **Vaccination & health**: medicine inventory, dosage calculation, vaccination/treatment events, veterinary cost allocation.
11. **Purchase lots**: bulk animal acquisition with cost allocation.

### Phase 3 — Commercial & Analytics (weeks 9–12)

12. **Payment gateway integration**: subscription billing per organization.
13. **Advanced analytics**: weight projections, profitability per compañía, Hato comparisons, rankings.
14. **Global admin panel**: platform metrics, billing oversight, support tools.
15. **Notifications**: email alerts for gestation timelines, vaccination schedules, settlement events.

---

## 10. What to Reuse from Control-Inventario (with Caution)

The legacy app is a valuable **domain reference**, not a codebase to fork.

### Reusable concepts (validate, then adapt)

| Concept | Why reuse | What to change |
|---|---|---|
| **Reproduction state machine** (celo → servicio → gestación → parto) | Proven domain logic. The 4-table model (`diagnosticos_celo`, `servicios`, `diagnosticos_gestacion`, `partos`) is sound. | Rebuild on Laravel Eloquent with proper state transitions, events, and observers. |
| **Animal stage calculation** (`CalculadorEdad`) | Age-based stage bucketing (Ternero/Novillo/Adulto) with configurable month thresholds. | Extract into a domain service class with explicit business rules, unit-tested. |
| **Export/import structure** (JSON with nested relations) | The export-animales format with inline vacunas, eventos, movimientos is practical. | Rebuild with Laravel Excel + queue jobs for large datasets. Add integrity hashes. |
| **Compañía profit calculation** | The `(precio_venta - gastos) * porcentaje` logic is useful as a starting point. | Formalize with entry date, entry weight/value, ownership ledger, proper financial rounding, audit trail, and immutable transaction records. |
| **Filters system** (saved user filters as JSON) | Useful UX pattern for reusable animal queries. | Store as typed query objects, not raw JSON. Add sharing within organization. |
| **Movements log** (Hato transfer tracking) | Essential audit trail. The legacy `movimientos_rebano` table is straightforward. | Rebuild as `hato_transfers` with `organization_id` and reason field. Make it an append-only event log. |
| **Medicine/vaccination concepts** | Useful domain area, but insufficient financial modeling. | Redesign with stock batches, cost-per-ml, dosage weight snapshot, per-animal treatment costs, and shared cost allocation. |
| **Analytics ranking system** | Legacy validated ranking UX and calculation concepts: IVM/IVM-P for females, bull scorecards, EPD-style comparison, grouped A/B/C rankings, and invert ranking toggle. | Rebuild as tested domain services with stored calculation versions, explainable score breakdowns, and automatic retroactive projection refresh. |

### Do NOT reuse

| Item | Reason |
|---|---|
| **PHP custom router** (`router.php` + `web.php` table) | Laravel provides a battle-tested router with middleware pipeline. |
| **Vanilla JS SPA** (`Router.js`, `pages/*`) | Replace with React + React Router. The SPA approach is correct, the framework isn't. |
| **Raw PDO queries in controllers** | Massive SQL injection risk, no query builder safety. Laravel Eloquent + Query Builder required. |
| **Custom JWT helper** with hardcoded secret | Use Laravel Sanctum or a properly configured JWT package with environment-managed secrets. |
| **`Response::json()` static helper** | Laravel's response helpers and API resources replace this. |
| **Custom Validator** with rule strings | Laravel Form Requests and validation rules are more expressive and secure. |
| **File-based autoload** (`spl_autoload_register`) | Composer autoload with PSR-4. |
| **Hardcoded `date_default_timezone_set`** | Config-based timezone per organization. |

---

## 11. Suggested Technical Stack

| Layer | Choice | Rationale |
|---|---|---|
| **Backend framework** | Laravel 12 (PHP 8.3+) | Mature ecosystem, built-in auth, queue, scheduler, Eloquent ORM, API resources. Close to legacy PHP but with modern patterns. |
| **API style** | RESTful JSON API | Laravel API resources + Form Requests. OpenAPI/Scribe docs auto-generated. |
| **Authentication** | Laravel Sanctum (SPA) or Passport (if OAuth needed later) | Token-based, refreshable, scoped to organizations. |
| **Database** | PostgreSQL 16 (primary) or MySQL 8.0+ | Row-level security potential for multi-tenancy. JSONB for flexible animal attributes. Use PostgreSQL for stricter data integrity. |
| **Frontend** | React 19 + TypeScript + React Router | Modern SPA with component architecture, type safety, rich ecosystem. |
| **UI component library** | Tailwind CSS + Radix UI or shadcn/ui | Utility-first CSS + accessible headless components. |
| **State management** | TanStack Query (server state) + Zustand (client state) | Avoid Redux over-engineering. Query handles cache/invalidation; Zustand for UI state. |
| **PDF/Export** | Laravel Excel (maatwebsite) + DomPDF or Browsershot | Reliable, tested libraries. Queue large exports. |
| **Queue & Jobs** | Laravel Horizon (Redis) | Async exports, notifications, scheduled reports. |
| **Testing** | PHPUnit + Pest (backend), Vitest + React Testing Library (frontend) | Full coverage from day one. The legacy's lack of tests is a lesson. |
| **CI/CD** | GitHub Actions | Lint → test → build → deploy pipeline. |
| **Deployment** | Laravel Forge + AWS/DigitalOcean | Managed servers, zero-downtime deploys, horizon daemon. |
| **Monitoring** | Laravel Telescope (dev) + Sentry (prod) | Error tracking, performance monitoring. |

### Why not another stack?

- **Node.js/NestJS**: Viable, but the team has PHP domain knowledge from the legacy app. Laravel accelerates delivery for a livestock platform.
- **Go**: Excellent for performance, but slower to build SaaS features (auth, billing, multi-tenancy boilerplate).
- **Django/Rails**: Strong alternatives but the PHP→Laravel migration path is lower risk given the existing domain expertise.

---

## 12. Initial Data Migration Strategy

The legacy app is single-tenant (one user → one set of data). Hatolab is multi-organization.

### Migration approach: ETL pipeline with manual seeding

1. **Export legacy data** using the existing `GET /api/exportar/todo` endpoint (or direct MySQL dump).
2. **Map and transform**:
   - Legacy `usuarios` → Hatolab `users` + default `organization`.
   - Legacy `rebanos` → Hatolab `hatos` with `organization_id` from the mapped user.
   - Legacy `animales` → Hatolab `animals` with species defaulted to `bovino`; preserve `birth_date` separately from `entry_date`.
   - Legacy `companias` → Hatolab `investment_agreements` with the legacy `operador` mapped to `operator_user_id` and the legacy investor inserted as the single `investment_participants` row (`role = investor`, `share_pct = 100`). If a legacy compañía has multiple investors, seed one participant row per investor and validate `share_pct` sums to 100.
   - Legacy `ventas`, `compras`, `gastos` → Hatolab equivalents with organization scoping.
   - Legacy reproduction tables → Hatolab reproduction module (when built in Phase 2).
3. **Validate**: run integrity checks (FOREIGN KEY orphans, duplicate emails, negative weights).
4. **Load** via Laravel seeders or a dedicated migration command.
5. **Archive** legacy data as read-only snapshot.

**Decision**: Migration is deferred post-MVP unless a single legacy user needs to be onboarded during development. Build the new system clean first, then write the migration for existing data.

---

## 13. Risks and Open Decisions

| Risk / Decision | Status | Mitigation |
|---|---|---|
| **Multi-tenancy isolation** | Open | Decide: shared database with `organization_id` scoping (simpler, cheaper) or database-per-tenant (stronger isolation, more ops). Shared DB with row-level policies in PostgreSQL is the recommendation. |
| **Species modeling** | Open | Hard-code bovino/bufalino enums or make species a configurable table? Enum is fine for now; only two values. |
| **Animal ownership model** | Open | Decide whether owners must always be users or can start as external contacts. Recommendation: support both to avoid forcing every investor into login on day one. |
| **Cost allocation targets** | Open | Decide which operational costs can be assigned directly to animal, Hato, investment agreement, or whole organization. Recommendation: use a generic allocation ledger. |
| **Ranking formula versioning** | Open | IVM/IVM-P and scorecard formulas may evolve. Store formula version and score breakdown per calculation to explain historical rankings. |
| **Offspring ownership complexity** | Risk | Compañía offspring splits can get legally complex. Start simple: offspring inherit parent's agreement. Add override capacity later. |
| **Payment gateway integration** | Deferred | Which gateway? MercadoPago (LatAm), Stripe (global), or both? Decision needed before Phase 3. |
| **Legacy data migration timing** | Open | Migrate early to validate domain model, or after MVP to avoid dragging legacy tech debt? Recommendation: after MVP feature set is stable (Phase 1–2 done). |
| **PDF report reliability** | Risk (legacy pain) | Use Browsershot (headless Chrome) for pixel-perfect PDFs, or DomPDF for simpler reports. Test with real data from day one. |
| **Localization / i18n** | Deferred | Start English-only. Spanish UI is a known need from legacy users. Use Laravel localization + React i18n from the start with English as fallback. |
| **Offline/field support** | Deferred | Many livestock operations happen in areas with poor connectivity. Progressive Web App (PWA) with local-first sync is a future consideration. |

---

## 14. Rules from Legacy Lessons Learned

1. **No hardcoded secrets.** Every secret lives in `.env`, never committed.
2. **Tests from day one.** Feature = code + test. No exceptions.
3. **No runtime uploads in the repo.** Uploads go to cloud storage (S3/DigitalOcean Spaces) or a dedicated volume, never in the code tree.
4. **Reports must pass a 100-animal smoke test** before being shipped.
5. **Every user action is scoped to an organization.** No query runs without an `organization_id` filter.
6. **Soft deletes for animals and compañías.** Nothing is ever truly deleted from production — only archived.
7. **Costs are ledger entries.** Do not overwrite financial history; append adjustments.
8. **Treatment decisions keep snapshots.** Store weight, dose, unit cost, and allocation at the moment of care.
9. **No manual recalculation buttons.** Source changes trigger automatic retroactive projection updates.
10. **Rankings are explainable.** Store score components, formula version, and evidence used.

---

## 15. Next Implementation Step

1. **Set up Laravel project** with Sanctum auth, PostgreSQL, and PHPUnit/Pest.
2. **Create core migrations**: users, organizations, user_roles, hatos, animals, animal_ownerships, investment_agreements, transfers, medicine stock, treatments, cost allocations, and projections.
3. **Build auth API**: register, login, logout, refresh, verify.
4. **Build organization API**: CRUD + invitation system.
5. **Commit to `hatolab` repo** with conventional commits (`feat:`, `chore:`, `test:`).
6. **CI pipeline**: lint → test on push.
7. **Run AutoSkills after scaffolding**: once Laravel + React + TypeScript + Tailwind exist, run `npx autoskills --dry-run` first, then `npx autoskills` if the detected design/frontend skills look useful.

---

## Appendix: Entity Sketch (Mermaid)

```mermaid
erDiagram
    User ||--o{ UserRole : has
    UserRole }o--|| Organization : belongs_to
    Organization ||--o{ Hato : owns
    Organization ||--o{ Investment : contains
    Hato ||--o{ Animal : groups
    Animal ||--o| Animal : "parent_of"
    Animal ||--o{ Investment : subject_of
    Animal ||--o{ Transfer : moved_in
    User ||--o{ Investment : "operator (single)"
    Investment ||--o{ InvestmentParticipant : "has participants"
    User ||--o{ InvestmentParticipant : "user participant"
    Contact ||--o{ InvestmentParticipant : "contact participant"
    Investment ||--o{ AnimalOwnership : "group owner"
    User ||--o{ AnimalOwnership : "direct owner (user)"
    Contact ||--o{ AnimalOwnership : "direct owner (external)"

    User {
        int id PK
        string email UK
        string password
        string name
        string global_role "admin|user"
    }

    UserRole {
        int user_id FK
        int organization_id FK
        string role "owner|operator|investor|viewer"
    }

    Organization {
        int id PK
        string name
        string slug UK
        int owner_id FK
        string status "active|suspended"
    }

    Hato {
        int id PK
        int organization_id FK
        string name
        string description
    }

    Animal {
        int id PK
        int hato_id FK
        string name
        string species "bovino|bufalino"
        string sex "male|female"
        date birth_date
        date entry_date
        string stage "calf|heifer|adult"
        string reproductive_status
        decimal entry_weight_kg
        decimal entry_value
        decimal entry_price_per_kg
        int mother_id FK "nullable"
        int father_id FK "nullable"
        string status "active|sold|deceased"
    }

    Investment {
        int id PK
        int organization_id FK
        int animal_id FK
        int operator_user_id FK
        decimal entry_weight_kg
        decimal entry_value
        decimal entry_price_per_kg
        decimal offspring_split_pct
        decimal exit_weight_kg "nullable"
        decimal exit_value "nullable"
        decimal expenses_total
        string status "pending|active|settled|closed"
    }

    InvestmentParticipant {
        int id PK
        int agreement_id FK
        int user_id FK "nullable"
        int contact_id FK "nullable"
        string role "operator|investor"
        decimal share_pct
    }

    AnimalOwnership {
        int id PK
        int organization_id FK
        int animal_id FK
        string owner_kind "individual|agreement"
        int owner_user_id FK "nullable"
        int owner_contact_id FK "nullable"
        int agreement_id FK "nullable"
        decimal ownership_pct
        boolean is_representative
        date effective_from
        date effective_to "nullable"
        string source
    }

    Contact {
        int id PK
        int organization_id FK
        string full_name
        string id_number
        string kind "person|company"
    }

    Transfer {
        int id PK
        int animal_id FK
        int from_hato_id FK
        int to_hato_id FK
        int performed_by FK
        date transferred_at
        string reason
    }
```

---

*This blueprint is a living document. Update it as decisions are made and the product evolves.*
