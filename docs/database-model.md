# Hatolab — Database Model (v1)

Pre-migration design document. Not final SQL. Defines the v1 shape that the first Laravel migrations must follow; column types, FK actions, and partial indexes get refined in the migrations themselves.

**Outcome**: a multi-tenant schema where every business fact is an append-only event, every aggregate has a single projection owner, and changes ripple automatically — no manual recalculate buttons, no overwritten financial history, no single-tenant debt inherited from the legacy app.

## Quick path

1. Read §1 principles and §2 module map to understand the model philosophy.
2. Read §3 tables (the core) and §4 truth/projection split.
3. Read §6 legacy mapping to understand what carries over and what changes.
4. Use §8 as the first migration batch when scaffolding Laravel.
5. Track decisions in §7 as they are closed.

---

## 1. Design principles

| # | Principle | Why it matters |
|---|---|---|
| 1 | **Multi-tenant by `organization_id`.** Every business table carries `organization_id` and is queried through a global scope. | Hard isolation boundary; the legacy app was single-tenant by user. |
| 2 | **Append-only ledgers for facts, mutable rows only for state.** Money, weight, dose, and ownership changes are events, not overwrites. | Auditable history; retroactive recalculation is trivial. |
| 3 | **Source of truth vs. projection is explicit.** Every aggregate has a single owner table. Dashboards read projections. | No manual "recalculate" buttons. Fast reads, no full re-scan. |
| 4 | **No "god rows".** Configuration (`etapa`, `reproductive_status`, `cost_type`, `allocation_target`) is data, not hardcoded enums, *except* species (bovino/bufalino only — enum is fine). | Easy evolution; can be changed per organization. |
| 5 | **Soft delete + audit trail.** `deleted_at` and `archived_reason` on every business row. | Legacy taught us nothing is ever truly deleted. |
| 6 | **Snapshot fields on financial events.** Treatments, transfers, settlements, and ownership changes store the value, weight, dose, and unit cost at the moment of the event. | Re-costing history does not break old reports. |
| 7 | **PostgreSQL conventions.** `uuid` for public IDs, `bigint` internal PKs, `timestamptz`, `numeric(p,s)` for money, `jsonb` only for free-form attributes. | Operational safety, multi-tenant indexing, type rigor. |
| 8 | **Every table names its tenant scope and its write event.** A new engineer must answer "who can write this and for which organization" by looking at the table. | Multi-tenancy bugs are unrecoverable. |

---

## 2. Table groups / modules

| Module | Group | Purpose | Phase |
|---|---|---|---|
| Platform | `tenancy` | `organizations`, `users`, `user_roles`, `contacts`, `audit_logs` | 1 |
| Domain core | `herd` | `hatos`, `animals`, `animal_ownerships`, `hato_transfers` | 1 |
| Domain core | `lineage` | `animal_parents` (closure), `births` | 2 |
| Economics | `investment` | `investment_agreements`, `investment_participants`, `offspring_allocations` | 1 |
| Economics | `ledger` | `weight_events`, `valuation_events`, `ownership_events` | 1–2 |
| Health | `pharmacy` | `medicines`, `medicine_stock_batches`, `medicine_stock_movements` | 2 |
| Health | `care` | `veterinary_visits`, `treatment_events`, `treatment_animal_applications`, `operational_costs`, `cost_allocations` | 2 |
| Reproduction | `reproduction` | `heat_diagnoses`, `services`, `pregnancy_diagnoses`, `births` | 2 |
| Analytics | `projections` | `animal_metric_snapshots`, `agreement_metric_snapshots`, `hato_metric_snapshots`, `ranking_scores`, `ranking_components` | 3 |
| Platform | `commerce` | `subscriptions`, `invoices`, `payments` | 3 |
| Platform | `admin` | `global_settings`, `feature_flags` | 1–3 |

Module names are directory hints; tables themselves are global and prefixed only when they collide with platform concepts (e.g. `audit_logs`, `feature_flags`).

---

## 3. Proposed tables (Phase 1–2 core)

Columns shown are *key* columns. Engine defaults (`id`, `created_at`, `updated_at`, `deleted_at`) are present on every business table unless flagged otherwise.

### 3.1 Tenancy

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `organizations` | `id`, `name`, `slug`, `owner_user_id`, `status` (active/suspended), `timezone`, `currency`, `settings jsonb` | self-owned by `users` | `slug` unique, `idx(status)` |
| `users` | `id`, `email`, `password`, `name`, `phone`, `global_role` (admin/user), `email_verified_at`, `last_login_at` | belongs to many `organizations` | `email` unique |
| `user_roles` | `user_id`, `organization_id`, `role` (owner/operator/investor/viewer), `invited_by`, `joined_at` | pivot | PK `(user_id, organization_id)`, `idx(organization_id, role)` |
| `contacts` | `id`, `organization_id`, `full_name`, `id_number`, `phone`, `email`, `kind` (person/company), `notes` | used by ownership when no `users` row exists | `idx(organization_id, full_name)` |
| `audit_logs` | `id`, `organization_id`, `actor_user_id`, `entity_type`, `entity_id`, `action`, `before jsonb`, `after jsonb`, `at` | none | `idx(organization_id, entity_type, entity_id, at)` |

### 3.2 Herd

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `hatos` | `id`, `organization_id`, `name`, `code`, `description`, `is_active`, `archived_reason` | belongs to `organizations` | unique `(organization_id, name)`, `idx(organization_id, is_active)` |
| `animals` | `id`, `organization_id`, `hato_id`, `name`, `identification`, `species` (bovino/bufalino, enum), `sex` (male/female), `birth_date`, `entry_date`, `entry_weight_kg`, `entry_value`, `entry_price_per_kg`, `entry_origin` (purchase/gift/inheritance/exchange/unknown), `entry_notes`, `status` (active/sold/deceased/transferred_out), `reproductive_status` (open/pregnant/lactating/bull/fattening/null), `mother_animal_id`, `father_animal_id`, `birth_hato_id` | `hato_id` → `hatos`; `mother/father` self-FK | `idx(organization_id, hato_id)`, `idx(organization_id, status)`, `idx(organization_id, species, sex)`, `check(birth_date <= entry_date)` is **not** enforced (gift/inheritance may pre-date) — guard in service layer |
| `animal_ownerships` | `id`, `organization_id`, `animal_id`, `owner_kind` (individual/agreement), `owner_user_id` (nullable), `owner_contact_id` (nullable), `agreement_id` (nullable), `ownership_pct` (numeric 5,2), `is_representative` boolean, `effective_from`, `effective_to` (nullable), `source` (purchase/agreement/transfer/offspring/manual) | `animal_id` → `animals`; when `owner_kind = individual` exactly one of `owner_user_id`/`owner_contact_id` is non-null; when `owner_kind = agreement` `agreement_id` is non-null | `idx(animal_id, effective_from)`, partial unique `(animal_id) WHERE is_representative = true`, `check((owner_kind = 'individual' AND owner_user_id IS NOT NULL OR owner_contact_id IS NOT NULL AND agreement_id IS NULL) OR (owner_kind = 'agreement' AND agreement_id IS NOT NULL AND owner_user_id IS NULL AND owner_contact_id IS NULL))` |
| `hato_transfers` | `id`, `organization_id`, `animal_id`, `from_hato_id` (nullable), `to_hato_id`, `reason`, `transferred_at`, `actor_user_id` | append-only log | `idx(animal_id, transferred_at)`, `idx(organization_id, to_hato_id)` |

### 3.3 Investment

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `investment_agreements` | `id`, `organization_id`, `animal_id`, `operator_user_id`, `entry_date`, `entry_weight_kg`, `entry_value` (nullable), `entry_price_per_kg` (nullable), `offspring_split_pct`, `exit_date`, `exit_weight_kg`, `exit_value`, `status` (pending/active/settled/closed), `started_at`, `settled_at`, `closed_at` | `animal_id`; `operator_user_id` is the single operator anchor (mirrors the `operator` row in `investment_participants`); growth/profit split lives entirely in `investment_participants.share_pct` | `idx(organization_id, status)`, `idx(animal_id)`, `idx(operator_user_id)` |
| `investment_participants` | `id`, `organization_id`, `agreement_id`, `user_id` (nullable), `contact_id` (nullable), `role` (operator/investor), `share_pct` (numeric 5,2), `effective_from`, `effective_to` (nullable), `joined_at`, `left_at` (nullable), `change_reason` (nullable) | day-one: a Compañía has exactly one `operator` row and zero-or-more `investor` rows; the operator must be a `user`; investors can be a `user` or a `contact`. **Shares are effective-dated and editable**: a share edit is not an in-place `UPDATE` — the service closes the current row (`effective_to = change_date`) and inserts a new row (`effective_from = change_date`, `effective_to = NULL`); historical rows are immutable. The current share per participant is the row where `effective_to IS NULL`. | PK `(agreement_id, user_id, contact_id, role, effective_from)` (handle nulls via partial unique indexes per arm), `check(share_pct > 0 AND share_pct <= 100)`, `check(effective_to IS NULL OR effective_to > effective_from)`, partial unique `(agreement_id) WHERE role = 'operator' AND effective_to IS NULL` (exactly one current operator per agreement), partial unique enforcing `sum(share_pct) = 100` over rows where `effective_to IS NULL` per `agreement_id` enforced in service layer; `idx(agreement_id, effective_from)`, `idx(organization_id, role)`, partial `idx(agreement_id) WHERE effective_to IS NULL` for the "currently effective shares" view; every share change also writes an `audit_logs` row (entity = `investment_participant`, action = `share_changed`, before/after `share_pct`) |
| `offspring_allocations` | `id`, `agreement_id`, `offspring_animal_id`, `allocation_pct`, `effective_from` | for the offspring sub-model | unique `(agreement_id, offspring_animal_id)` |

### 3.4 Ledger (append-only)

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `weight_events` | `id`, `organization_id`, `animal_id`, `weight_kg`, `measured_at`, `source` (scale/estimate/inferred), `notes` | `animal_id` → `animals` | `idx(animal_id, measured_at)`, `idx(organization_id, measured_at)` |
| `valuation_events` | `id`, `organization_id`, `agreement_id` (nullable), `animal_id`, `value`, `price_per_kg`, `kind` (entry/sale/adjustment), `at` | agreement/animal | `idx(agreement_id, at)` |
| `ownership_events` | `id`, `organization_id`, `animal_id`, `actor_user_id`, `before jsonb`, `after jsonb`, `reason`, `at` | mirrors `animal_ownerships` history | `idx(animal_id, at)` |

### 3.5 Health (Phase 2)

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `medicines` | `id`, `organization_id`, `name`, `concentration`, `route`, `unit` (ml/dose/tablet), `default_dose_per_kg`, `is_active` | catalog | `idx(organization_id, name)` |
| `medicine_stock_batches` | `id`, `organization_id`, `medicine_id`, `lot_code`, `purchased_at`, `expires_at`, `total_volume`, `total_cost`, `remaining_volume`, `cost_per_volume_snapshot` | batches per purchase | `idx(medicine_id, expires_at)`, `check(remaining_volume >= 0)` |
| `medicine_stock_movements` | `id`, `batch_id`, `direction` (in/out/adjustment), `quantity`, `cost_per_volume_at_moment`, `reason`, `at` | append-only ledger | `idx(batch_id, at)` |
| `veterinary_visits` | `id`, `organization_id`, `vet_name`, `vet_id_number`, `visit_at`, `professional_cost`, `transport_cost`, `notes` | event header | `idx(organization_id, visit_at)` |
| `treatment_events` | `id`, `organization_id`, `veterinary_visit_id` (nullable), `kind` (vaccination/deworming/treatment/checkup), `performed_at`, `notes` | header | `idx(organization_id, performed_at)` |
| `treatment_animal_applications` | `id`, `treatment_event_id`, `animal_id`, `medicine_id`, `medicine_stock_batch_id`, `estimated_weight_kg`, `measured_weight_kg`, `dose_per_kg`, `dose_applied`, `medicine_cost_snapshot`, `allocated_vet_cost` | per-animal row with snapshots | `idx(animal_id)`, `idx(treatment_event_id)`, `idx(medicine_stock_batch_id)` |
| `operational_costs` | `id`, `organization_id`, `category` (transport/feed/labor/supplies/other), `amount`, `incurred_at`, `notes` | generic cost row | `idx(organization_id, incurred_at)`, `idx(organization_id, category)` |
| `cost_allocations` | `id`, `organization_id`, `source_type` (operational_cost/treatment_application/veterinary_visit), `source_id`, `target_type` (animal/hato/agreement/organization), `target_id` (nullable for organization), `amount`, `method` (direct/equal_split/weight_proportional/manual), `at` | generic allocation | `idx(target_type, target_id)`, `idx(source_type, source_id)` |

**Cost derivation (per spec)**: `medicine_stock_batches.cost_per_volume_snapshot = total_cost / total_volume` at purchase time. Example: a 500 ml bottle purchased for 150,000 yields a snapshot of 300 per ml. When a treatment consumes 8 ml from that batch, `treatment_animal_applications.medicine_cost_snapshot = dose_applied * cost_per_volume_at_moment`. The application row stores its own snapshot, so a later stock correction does not rewrite history. `allocated_vet_cost` carries the per-animal share of the parent `veterinary_visits.professional_cost`; sharing method lives in `cost_allocations.method` (default `equal_split` across `treatment_animal_applications` for the visit).

### 3.6 Reproduction (Phase 2)

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `heat_diagnoses` | `id`, `organization_id`, `animal_id`, `started_at`, `ended_at`, `symptoms`, `behavior`, `notes` | animal | `idx(animal_id, started_at)` |
| `services` | `id`, `organization_id`, `heat_diagnosis_id` (nullable), `animal_id`, `sire_animal_id` (nullable), `sire_external_name` (nullable), `kind` (natural/ai/embryo_transfer), `performed_at`, `notes` | `heat_diagnosis_id` → `heat_diagnoses`; sire FK self | `idx(animal_id, performed_at)` |
| `pregnancy_diagnoses` | `id`, `service_id`, `animal_id`, `diagnosed_at`, `method` (palpation/ultrasound), `result` (positive/negative), `notes` | service | `idx(animal_id, diagnosed_at)` |
| `births` | `id`, `organization_id`, `pregnancy_diagnosis_id` (nullable), `mother_animal_id`, `father_animal_id`, `birth_at`, `notes`, `offspring jsonb` (array of {sex, weight_kg, name, animal_id after create}) | mother self FK; `offspring_animal_id` resolved on actual `animals` create | `idx(mother_animal_id, birth_at)` |

### 3.7 Projections (Phase 1 forward, filled in Phase 3)

| Table | Key columns | Relations | Constraints / Indexes |
|---|---|---|---|
| `animal_metric_snapshots` | `id`, `organization_id`, `animal_id`, `as_of`, `metrics jsonb` (weight, age_days, gain_avg, treatments_cost, ownership_pct, status, current_hato_id), `stale` boolean | `animal_id` → `animals` | unique `(animal_id, as_of)`, partial `idx(animal_id) WHERE stale = true` |
| `agreement_metric_snapshots` | `id`, `organization_id`, `agreement_id`, `as_of`, `metrics jsonb` (days_active, weight_gain, total_costs, gross_value, projected_net, investor_return, operator_return) | `agreement_id` → `investment_agreements` | unique `(agreement_id, as_of)` |
| `hato_metric_snapshots` | `id`, `organization_id`, `hato_id`, `as_of`, `metrics jsonb` (headcount, total_weight, avg_age, total_value, total_costs_month) | `hato_id` → `hatos` | unique `(hato_id, as_of)` |
| `ranking_scores` | `id`, `organization_id`, `subject_type` (animal/agreement/hato), `subject_id`, `kind` (ivm/ivm_p/bull_scorecard/epd/grouped), `formula_version`, `score`, `group_label` (A/B/C), `as_of` | polymorphic subject | `idx(organization_id, kind, as_of)`, `idx(subject_type, subject_id)` |
| `ranking_components` | `id`, `ranking_score_id`, `key`, `value`, `weight`, `evidence jsonb` | breaks down each score | `idx(ranking_score_id)` |

---

## 4. Source of truth vs. calculated projections

| Concept | Source of truth | Projection (read model) | Refresh trigger |
|---|---|---|---|
| Current animal weight | `weight_events` (last row) | `animal_metric_snapshots.metrics.weight_kg` | insert on `weight_events` |
| Hato headcount / total weight | `animals` + `weight_events` + `hato_transfers` | `hato_metric_snapshots` | transfer / weight event / animal status change |
| Animal total cost | `treatment_animal_applications.medicine_cost_snapshot` + `cost_allocations.amount` summed | `animal_metric_snapshots.metrics.treatments_cost` | treatment / cost allocation |
| Agreement net profit / investor return | `investment_agreements` + summed costs + `valuation_events` + effective-dated `investment_participants.share_pct` (or the share row whose `effective_from`/`effective_to` window covers the report's `as_of`) | `agreement_metric_snapshots.metrics` | any cost / valuation event touching the agreement, **or a participant share change** |
| Ownership exposure | `animal_ownerships` (current row) | included in `animal_metric_snapshots` | ownership event |
| IVM / IVM-P / scorecard / EPD | raw reproduction + growth events | `ranking_scores` (kind = `ivm` / `ivm_p` / `bull_scorecard` / `epd`) + `ranking_components` | reproduction event / weight event / animal status change |
| Hato monthly cost | `operational_costs` + `cost_allocations` | `hato_metric_snapshots.metrics.total_costs_month` | cost allocation |

**Legacy analytics concepts preserved** (rebuilt, not copy-pasted): IVM for cows with reproductive history, IVM-P provisional for females without births yet, bull scorecard from reproductive + offspring indicators, EPD-style comparison against Hato averages, grouped A/B/C ranking via `ranking_scores.group_label` so animals are never compared across incompatible reproductive stages, and an invert ranking toggle in the UI driven by `score` sign/direction on the read model — never by frontend sorting alone.

Rule: a UI field that says "current X" must read from a projection. The dashboard never runs aggregation SQL on the live tables.

---

## 5. Automatic recalculation strategy

1. **Write-time**: a domain event is dispatched whenever a source row is inserted/updated (Laravel Observer → queued job). The job marks affected projections as `stale = true`. **Participant share edits follow the append-only pattern** — a change is a closing `UPDATE` on the current row plus a fresh `INSERT`, so the observer still fires the correct `ParticipantShareChanged` event and the projection pipeline runs end-to-end.
2. **Read-time**: a projection row is read; if `stale = true` or missing for the relevant `as_of`, the API returns the last good snapshot plus a `recalculating` flag. Dashboards show a subtle badge; exports block until the projection is fresh.
3. **Recompute job**: a per-aggregate job (e.g. `RefreshAnimalMetricsJob`) recomputes the projection from source rows and clears `stale`. Jobs are idempotent and versioned.
4. **Backfill**: a `php artisan projections:rebuild` command rebuilds a whole module's projections from scratch. Used during development and after bulk legacy imports.
5. **Versioning**: every projection row stores `formula_version`. When the formula changes, the previous version is preserved for historical explainability.
6. **No manual recalculate button exists in the UI.**

Pipeline at a glance:

```
INSERT/UPDATE on source row
  └─> Domain event (Laravel Observer)
        └─> Queue job: mark affected projections stale
              └─> Queue job: recompute projection(s)
                    └─> Projection row updated, stale cleared
```

**Worked example — a new weight event**:

1. Operator records `weight_events` row for animal #42, 480 kg, today.
2. Observer emits `WeightRecorded(animal_id=42, measured_at=today)`.
3. `MarkProjectionsStaleJob` flips `animal_metric_snapshots.stale = true` for animal #42 and `hato_metric_snapshots.stale = true` for the animal's current Hato.
4. `RefreshAnimalMetricsJob` recomputes animal #42's metrics (current weight = 480, age-adjusted gain, total cost, ownership exposure) and `RefreshHatoMetricsJob` recomputes the Hato's headcount, total weight, and monthly cost. Both clear their `stale` flag.
5. The dashboard's next read of "current weight" returns the fresh snapshot. If step 3–4 had not finished, the API returns the previous snapshot with `recalculating: true`; the UI shows a small badge.
6. Because the weight event itself is immutable, a later correction (deleted weight row, new measurement) re-emits the event and the pipeline runs again — no human action required.

**Worked example — a participant share change** (effective 2026-07-01):

1. Operator edits investor X's `share_pct` from 30% to 40%, effective 2026-07-01.
2. Service closes the current row: `UPDATE investment_participants SET effective_to = '2026-07-01' WHERE ... AND effective_to IS NULL`.
3. Service inserts the new row: `INSERT INTO investment_participants (..., share_pct = 40, effective_from = '2026-07-01', effective_to = NULL, change_reason = 'partner buy-in')`.
4. Service writes an `audit_logs` row with before/after `share_pct` and the reason.
5. Observer emits `ParticipantShareChanged(agreement_id, effective_from = '2026-07-01')`.
6. `MarkProjectionsStaleJob` flips `agreement_metric_snapshots.stale = true` for the agreement. Historical `as_of` snapshots are not invalidated: they keep the share row that was effective on their `as_of` date.
7. `RefreshAgreementMetricsJob` recomputes `days_active`, `weight_gain`, `total_costs`, `gross_value`, `projected_net`, and per-participant `investor_return` / `operator_return` from the **currently effective** share set (rows where `effective_to IS NULL`).
8. A past-month settlement report dated 2026-06-15 still resolves investor X to 30%, because that report reads the share row whose window covers 2026-06-15 — the edit never rewrites history.

---

## 6. Legacy schema mapping

| Legacy table | Status | Hatolab target | What changes / why |
|---|---|---|---|
| `usuarios` | Adapt | `users` + `organizations` (one user → one default org in migration) | Multi-tenant; single user can belong to many orgs. |
| `rebanos` | Rename | `hatos` | Official domain term "Hato". Adds `organization_id`, soft delete, archive reason. |
| `animales` | Refactor | `animals` | Splits `fecha_nacimiento` from `fecha_entrada`; adds `entry_origin`; makes entry value & price-per-kg both optional; adds lineage FKs; drops `usuario_id` (replaced by `organization_id`). |
| `filtros_guardados` | Redesign | `saved_filters` (typed query objects, per organization) | Currently raw JSON. Will be a Phase 1 add-on. |
| `medicamentos` | Refactor | `medicines` + `medicine_stock_batches` + `medicine_stock_movements` | Splits catalog from stock. Adds `cost_per_volume` snapshot, batch expiration, append-only movement ledger. |
| `vacunaciones` | Split | `veterinary_visits` (header) + `treatment_events` + `treatment_animal_applications` | Currently a vaccination is one row; in Hatolab a vet visit is one event with many per-animal applications, each with weight snapshot, dose, and cost snapshot. |
| `vacunacion_animales` | Replace | `treatment_animal_applications` | Adds weight snapshots, dose, cost snapshots, allocated vet cost. |
| `diagnosticos_celo` | Rename | `heat_diagnoses` | English name, same shape, scoped to `organization_id`. |
| `servicios` | Refactor | `services` | Adds `sire_external_name` for off-farm sires; keeps legacy fields. |
| `diagnosticos_gestacion` | Rename | `pregnancy_diagnoses` | English name, same shape. |
| `partos` | Refactor | `births` + `animals` (offspring created as proper animal rows) | Offspring become first-class `animals` rows with their own ownership / investment. `births.offsspring jsonb` is only a delivery log; ownership is set on the resulting `animals` via `offspring_allocations`. |
| `companias` | Refactor | `investment_agreements` | Adds `entry_value`/`entry_price_per_kg`/nullability, status machine (pending/active/settled/closed), investor + operator split, offspring split, snapshot fields for entry/exit. |
| `ventas` | Refactor | `sales` | Adds `organization_id`, `weight_at_sale_kg`, polymorphic `target_organization_id` (or external buyer as `contact`). |
| `refresh_tokens` | Replace | use Laravel Sanctum's `personal_access_tokens` | Do not roll our own JWT helper. |
| `movimientos_rebano` | Refactor | `hato_transfers` | Append-only, `organization_id`, `reason`, `actor_user_id`, nullable `from_hato_id` (first assignment). |
| `gastos` | Refactor | `operational_costs` + `cost_allocations` | Splits the cost row from the allocation rule; one cost can be split across many targets with explicit method. |

Discarded (rebuilt, do not import):
- Hardcoded ENUMs (`etapa`, `estado_reproductivo`, `estado_general`) — replaced by computed values + per-organization configuration where it matters.
- Legacy `activo` TINYINT — replaced by `deleted_at` soft delete.
- `costo_cabeza` and `dia_corte` on `rebanos` — out of scope for v1; can be added later as `hato_settings`.

---

## 7. Open decisions / risk areas

| # | Decision / risk | Status | Proposed default |
|---|---|---|---|
| D1 | Participants (investors and operator) as `users` only, or also `contacts`? | Resolved | Participants can be a `user` or a `contact`. The operator must be a `user` (they log in and operate). Investors can be either. Enforced by the row shape of `investment_participants`. |
| D2 | Multi-investor agreements (one animal, several investors) | Resolved | Day-one. A Compañía carries N investors via `investment_participants.share_pct` (sums to 100%). Single-investor is just the N=1 case of the same model. |
| D3 | Offspring ownership inheritance | Open | v1: offspring inherit parent's agreement split via `offspring_allocations`. Manual override on offspring. |
| D4 | Offspring sold before agreement closes — split accrual | Open | Treat offspring as a separate agreement; carry over parent's split. |
| D5 | Ranking formula versioning | Open | v1 stores `formula_version`; first version is documented in code and pinned in tests. |
| D6 | Cost allocation method coverage | Open | v1 ships `direct` and `equal_split`. `weight_proportional` ships in Phase 2 once weights are reliable. |
| D7 | `birth_date <= entry_date` | Soft rule | Enforce in the service layer with a clear error; do not DB-enforce (inheritance / re-entry edge cases). |
| D8 | Multi-tenant isolation depth | Open | Shared DB with `organization_id` scope + PostgreSQL row-level security policies on the most sensitive tables (`investment_agreements`, `cost_allocations`, `audit_logs`). |
| D9 | Soft delete vs. archive workflow | Open | Soft delete is the v1 default. Hard delete reserved for `audit_logs` rotation and `personal_access_tokens`. |
| D10 | `animal_ownerships` history retention | Open | Keep forever. Ownership is a legal ledger. |
| D11 | `weight_events` source trust | Open | "estimate" rows are flagged. Reports can choose to include or exclude them. |
| D12 | Currency & FX | Open | `organizations.currency` is the v1 store. Multi-currency per agreement is out of scope. |
| D13 | Photo storage | Open | S3-compatible object store; URL stored on `animals.foto_url`. Path is in DB, file in bucket. |
| D14 | Participant share editability | Resolved | Shares are **effective-dated** on `investment_participants` (`effective_from` / `effective_to`). An edit closes the current row and inserts a new one; historical rows are immutable. Every change writes an `audit_logs` row (entity = `investment_participant`, action = `share_changed`, before/after `share_pct`) and dispatches `ParticipantShareChanged` to refresh `agreement_metric_snapshots`. Historical projections at past `as_of` dates read the share row whose window covers that date, so share edits never rewrite settled history. |

---

## 8. First migration batch

This is the order the first set of Laravel migrations should follow. Each step is one migration file in the new repo. Phase 1 = weeks 1–4; Phase 2 starts the second batch.

| # | Migration | Creates | Depends on |
|---|---|---|---|
| 1 | `create_organizations_table` | `organizations` | — |
| 2 | `create_users_table` | `users` | — |
| 3 | `create_user_roles_table` | `user_roles` | 1, 2 |
| 4 | `create_contacts_table` | `contacts` | 1 |
| 5 | `create_audit_logs_table` | `audit_logs` | 1, 2 |
| 6 | `create_hatos_table` | `hatos` | 1 |
| 7 | `create_animals_table` | `animals` | 1, 6 |
| 8 | `create_animal_ownerships_table` | `animal_ownerships` | 1, 7, 2, 4 |
| 9 | `create_hato_transfers_table` | `hato_transfers` | 1, 6, 7, 2 |
| 10 | `create_weight_events_table` | `weight_events` | 1, 7 |
| 11 | `create_valuation_events_table` | `valuation_events` | 1, 7 |
| 12 | `create_ownership_events_table` | `ownership_events` | 1, 7, 2 |
| 13 | `create_investment_agreements_table` | `investment_agreements` | 1, 7, 2 |
| 14 | `create_investment_participants_table` | `investment_participants` | 13, 2, 4 |
| 15 | `create_offspring_allocations_table` | `offspring_allocations` | 13, 7 |
| 16 | `create_animal_metric_snapshots_table` | `animal_metric_snapshots` | 1, 7 |
| 17 | `create_agreement_metric_snapshots_table` | `agreement_metric_snapshots` | 1, 13 |
| 18 | `create_hato_metric_snapshots_table` | `hato_metric_snapshots` | 1, 6 |

**Phase 2 batch (week 5+):** medicines, stock batches, stock movements, veterinary visits, treatment events, treatment animal applications, operational costs, cost allocations, heat diagnoses, services, pregnancy diagnoses, births.

**Phase 3 batch (week 9+):** ranking_scores, ranking_components, subscriptions, invoices, payments, global_settings, feature_flags.

Conventions baked into every migration:
- `id bigserial primary key`, plus `public_id uuid unique not null default gen_random_uuid()`.
- `organization_id bigint not null references organizations(id)` on every business table.
- `created_at`, `updated_at`, `deleted_at` on every business table.
- Money columns: `numeric(14,2)`. Weights: `numeric(10,3)`. Percentages: `numeric(5,2)`.
- Index `(organization_id, <most-filtered-column>)` on every business table.
- Foreign keys: `on delete restrict` by default. `cascade` only for child rows that cannot exist without parent (e.g. `treatment_animal_applications` → `treatment_events`).

---

## 9. Module-level ERD (Mermaid)

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : "has (via user_roles)"
    ORGANIZATIONS ||--o{ USER_ROLES : scopes
    USERS         ||--o{ USER_ROLES : holds
    ORGANIZATIONS ||--o{ HATOS : owns
    ORGANIZATIONS ||--o{ ANIMALS : owns
    HATOS         ||--o{ ANIMALS : groups
    ANIMALS       ||--o{ ANIMAL_OWNERSHIPS : "owned by"
    USERS         ||--o{ ANIMAL_OWNERSHIPS : "owner (user)"
    CONTACTS      ||--o{ ANIMAL_OWNERSHIPS : "owner (external)"
    ANIMALS       ||--o{ HATO_TRANSFERS : moves
    ANIMALS       ||--o{ WEIGHT_EVENTS : "weighed"
    ANIMALS       ||--o{ INVESTMENT_AGREEMENTS : "subject of"
    INVESTMENT_AGREEMENTS ||--o{ OFFSPRING_ALLOCATIONS : "produces"
    ANIMALS       ||--o{ OFFSPRING_ALLOCATIONS : "allocated as offspring"
    ORGANIZATIONS ||--o{ AUDIT_LOGS : scoped

    INVESTMENT_AGREEMENTS ||--o{ INVESTMENT_PARTICIPANTS : "has"
    USERS         ||--o{ INVESTMENT_PARTICIPANTS : "user participant"
    CONTACTS      ||--o{ INVESTMENT_PARTICIPANTS : "contact participant"
    INVESTMENT_AGREEMENTS ||--o{ ANIMAL_OWNERSHIPS : "group owner"

    ANIMALS         ||--o{ TREATMENT_ANIMAL_APPLICATIONS : "treated"
    TREATMENT_EVENTS ||--o{ TREATMENT_ANIMAL_APPLICATIONS : applies
    VETERINARY_VISITS ||--o{ TREATMENT_EVENTS : triggers
    MEDICINES        ||--o{ MEDICINE_STOCK_BATCHES : "stocked as"
    MEDICINE_STOCK_BATCHES ||--o{ MEDICINE_STOCK_MOVEMENTS : "moves"
    MEDICINE_STOCK_BATCHES ||--o{ TREATMENT_ANIMAL_APPLICATIONS : "drawn from"
    OPERATIONAL_COSTS ||--o{ COST_ALLOCATIONS : "allocated via"

    ANIMALS ||--o{ ANIMAL_METRIC_SNAPSHOTS : "projected in"
    HATOS   ||--o{ HATO_METRIC_SNAPSHOTS    : "projected in"
    INVESTMENT_AGREEMENTS ||--o{ AGREEMENT_METRIC_SNAPSHOTS : "projected in"
    RANKING_SCORES ||--o{ RANKING_COMPONENTS : "explained by"

    ORGANIZATIONS {
        bigint id PK
        text name
        text slug UK
        bigint owner_user_id FK
        text status
    }
    USERS {
        bigint id PK
        text email UK
        text password
        text global_role
    }
    USER_ROLES {
        bigint user_id PK,FK
        bigint organization_id PK,FK
        text role
    }
    HATOS {
        bigint id PK
        bigint organization_id FK
        text name
        text code
        boolean is_active
    }
    ANIMALS {
        bigint id PK
        bigint organization_id FK
        bigint hato_id FK
        text species
        text sex
        date birth_date
        date entry_date
        numeric entry_weight_kg
        numeric entry_value
        numeric entry_price_per_kg
        text entry_origin
        text status
        bigint mother_animal_id FK
        bigint father_animal_id FK
    }
    INVESTMENT_AGREEMENTS {
        bigint id PK
        bigint organization_id FK
        bigint animal_id FK
        bigint operator_user_id FK
        date entry_date
        numeric entry_weight_kg
        numeric entry_value
        numeric entry_price_per_kg
        numeric offspring_split_pct
        text status
    }
    INVESTMENT_PARTICIPANTS {
        int id PK
        int organization_id FK
        int agreement_id FK
        int user_id FK "nullable"
        int contact_id FK "nullable"
        string role "operator|investor"
        decimal share_pct
        date effective_from
        date effective_to "nullable, share history window"
        date joined_at
        date left_at "nullable, membership window"
    }
    TREATMENT_ANIMAL_APPLICATIONS {
        bigint id PK
        bigint treatment_event_id FK
        bigint animal_id FK
        bigint medicine_stock_batch_id FK
        numeric estimated_weight_kg
        numeric measured_weight_kg
        numeric dose_applied
        numeric medicine_cost_snapshot
        numeric allocated_vet_cost
    }
    RANKING_SCORES {
        bigint id PK
        bigint organization_id FK
        text subject_type
        bigint subject_id
        text kind
        text formula_version
        numeric score
        text group_label
    }
```

---

## Checklist (reviewer / author)

- [ ] Every business table has `organization_id` and a `deleted_at` column.
- [ ] Money is `numeric(14,2)`, weights `numeric(10,3)`, percentages `numeric(5,2)`.
- [ ] Every snapshot field on a financial event is named `*_snapshot`.
- [ ] No table has a "recalculate" column or endpoint; refresh is a job.
- [ ] Every projection table has a unique `(subject, as_of)` constraint and a `stale` flag.
- [ ] No ENUM exists except `species` (bovino/bufalino) and a few status fields where the set is genuinely closed.
- [ ] Legacy `usuarios` is not imported directly; it is mapped through a one-time ETL into `users` + a default `organizations` row per legacy user.

## Next step

Hand this document to the engineer building the first Laravel migration batch (§8). When migrations land, refine column types, FK actions, and partial indexes in the migrations themselves and link back to this doc.
