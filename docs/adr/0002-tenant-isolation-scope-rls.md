# ADR-0002: Tenant isolation with a typed `Scope` and RLS with `FORCE`

- **Status**: Proposed (awaiting reviewer approval)
- **Date**: 2026-12-02
- **Origin**: spec `001-identity-tenancy` (FR-045 to FR-052, AC-3.x, SC-002), `research.md` R5 and R14
- **Constitution principles**: II (Multi-Tenancy), V (Data), VII (Security), XIV (Operational Simplicity), XV (Controlled Evolution)

## Context

All business data belongs to a Company (`company_id`) and, when applicable, to a Store (`store_id`). The Constitution
requires that cross-Company access be **impossible** (not merely unlikely) and that this be covered by automated
tests. The tenant must always come from the authenticated context on the backend, never from data sent by the client.

A model with only application-level filtering fails silently when someone forgets a `WHERE company_id = ...`,
especially in hand-written queries. The upcoming modules (catalog, Orders, Payments, Deliveries) will
multiply the number of queries, so the protection must be structural and apply from the first feature.

Isolation is the foundation of all following specs and is expensive to change later. That is why it is a significant
architectural decision.

## Decision

Adopt **two mandatory layers**, plus a configuration check and mandatory tests.

### 1. `Scope` type in the application

- The `Scope{companyID, storeID?}` type lives in the shared kernel `backend/internal/platform/tenantctx/`, so that
  `platform/db` can use it without depending on the `tenancy` module. `tenancy/public` merely re-exports it.
- The fields are unexported and the constructors are restricted. Only the authentication middleware, the routine
  orchestrator, and the test context build a valid `Scope`.
- Every Company-data repository receives `Scope` as a parameter. The zero value is rejected with
  `ErrNoTenantContext` (fail closed, FR-048).
- Every Company-scoped SQLC query includes `company_id = $n`. API operations do **not** receive the Company
  identifier as tenant authority (FR-045, FR-046).
- A `deleted` Company never produces a `Scope`, since all its Memberships are ended. A `deactivated` Company only
  produces a `Scope` for Owners, for consultation and reactivation (BR-010).

### 2. RLS in PostgreSQL

- `ENABLE` **and** `FORCE ROW LEVEL SECURITY` on all Company-scoped tables (`companies`, `stores`,
  `memberships`, `invitations`, `state_history`, `audit_events`, `idempotency_keys`).
- Each transaction sets `set_config('app.company_id', ..., true)` and `set_config('app.user_id', ..., true)`, and the value
  applies only within the transaction. Without context, `current_setting(..., true)` returns `NULL`, the policies evaluate to false,
  and no rows are returned (fail closed in the database as well).
- `INSERT` policies use `WITH CHECK` to prevent writing to another Company.
- `memberships` also allows reading by `user_id = app.user_id`, only for the "my Companies" listing
  (FR-038). Writing requires `company_id = app.company_id`.
- Per-User global tables (`users`, `sessions`, `one_time_tokens`, `rate_limit_counters`) have no Company RLS.
  `idempotency_keys` uses a policy by `user_id`.

### 3. Database roles and startup guard

- `compra_owner` owns the schema and runs the migrations.
- `compra_app` is the application role: `LOGIN NOSUPERUSER NOBYPASSRLS`, with DML only, and it never owns the tables.
- At startup, the process reads `pg_roles` and **refuses to start** if the application role has `rolsuper` or
  `rolbypassrls`. `/readyz` also reflects this check.

### 4. Mandatory tests

- A two-Company test for every Company-scoped resource, covering cross-Company listing, reading, writing, and deletion.
  It applies to every new spec.
- Schema guard: a test reads `pg_class.relrowsecurity` and `relforcerowsecurity` and fails if any table with
  `company_id` does not have RLS with `FORCE`.
- Integration tests run against a real PostgreSQL, with the `compra_app` role, never as a superuser.

## Alternatives considered

| Alternative | Why it was rejected |
|---|---|
| **Application-level filter only** | A forgotten `WHERE` leaks data without an error. It is exactly the risk that Constitution II requires eliminating. |
| **RLS only, without `Scope`** | Isolation would depend only on the database; context errors would appear late and unclearly. The type fails early, at compile time and in tests. |
| **Schema per tenant** | High operational cost (per-tenant migrations, pool, observability) for the current stage; conflicts with Constitution XIV. |
| **Database per tenant** | Same costs, at a larger scale, and without proven need. |
| **Application role with `BYPASSRLS` and manual filtering** | Turns off defense in depth; `FORCE` exists precisely so that it also applies to the table owner. |

## Consequences

**Positive**
- An oversight in code is blocked by the type; an oversight in hand-written SQL is blocked by the database.
- The guarantee is verifiable by tests and by the startup guard, not only by review.
- Future modules inherit the isolation without an additional decision.

**Negative and accepted risks**
- All access to Company tables needs a **transaction** with the session variables set. This imposes a single
  entry point (`WithScope`) and forbids queries outside it.
- Background routines must process **one Company at a time**, within its scope.
- The development and test environments need both roles. Provisioning is documented in the quickstart and
  in `backend/db/provision/roles.sql`.
- RLS policies have a small, but non-zero, query planning cost. If measurements show impact,
  the optimization must preserve `FORCE` and fail closed.
- A misconfigured migration role in production would be bypassed by the startup guard, but only for the
  application role. The `compra_owner` role must not be used by the API process.

## Reversal

Removing RLS weakens the guarantee and requires a new ADR that supersedes this one. `Scope` is independent of the database and
remains valid even if RLS changes.

## References

- `specs/001-identity-tenancy/research.md`: R5 (isolation), R14 (tests)
- `specs/001-identity-tenancy/data-model.md`: §5 (RLS policies)
- `specs/001-identity-tenancy/spec.md`: FR-045 to FR-052, BR-001, BR-010, AC-3.x, SC-002
- `.cursor/skills/saas-multi-tenancy/SKILL.md`: role guard and two-Company tests
