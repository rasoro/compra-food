# Tasks: Identity & Tenancy

**Input**: `specs/001-identity-tenancy/` (plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md)

**Prerequisites**: plan.md (required), spec.md (stories), research.md, data-model.md, contracts/, quickstart.md

**Date**: 2026-11-29 · **Go module**: `compra-food/backend` · **Frontend**: `frontend/`

**Tests**: included. Constitution XI requires unit tests for business rules and integration tests
with a real PostgreSQL for persistence, authorization, multi-tenancy and account flows. Each story opens with
its tests, which must fail before implementation.

**Organization**: by user story (spec.md), in priority order P1 → P3.

## Format

`- [ ] TID [P?] [US#?] Description with file path`

- **[P]**: can run in parallel (different files, no dependency on an incomplete task).
- **[US#]**: spec story. Required only in the story phases.
- Constrained fields are cited with the file name and entity.field, for example `data-model.md` followed by `users.email`.

## Path conventions

- Backend: `backend/` (module `compra-food/backend`).
- Frontend: `frontend/`.
- Migrations: `backend/db/migrations/`. SQLC queries: `backend/db/queries/<module>/`.
- Integration tests: `backend/tests/integration/<module>/`.

## Adjustments to the plan

- **`Scope` in the shared kernel**: the `Scope` type lives in `backend/internal/platform/tenantctx/` so that
  `platform/db` can use it without depending on `tenancy`. `tenancy/public` only re-exports it.
- **Three SQLC packages**: `identity`, `tenancy` and `platform` (the latter for rate-limit counters).
- **Permissions and authorizer in the foundation**: they are used by US2 (AC-2.8), so they go in phase 2.
- **Tools outside the approved list: replaced by reviewer decision**. Use `go vet` + `gofmt` in
  place of `golangci-lint`, and `tsc --noEmit` + Vite build in place of ESLint. No `@testing-library/react`
  or `jsdom`: the frontend has Vitest tests for pure functions only, and accessibility is checked
  manually (T216). Introducing any of them requires new approval.

---

## Phase 1: Setup (shared infrastructure)

**Purpose**: project structure, local environment and the decision documentation required by Constitution XV.

- [ ] T001 Create `backend/go.mod` with module `compra-food/backend` and the `go 1.26` directive
- [ ] T002 Create the folder structure from the plan (`backend/cmd/api`, `backend/internal/{platform,identity,tenancy}/...`, `backend/db/{migrations,queries/identity,queries/tenancy,queries/platform}`, `backend/tests/{integration,contract}`, `backend/api`) with a `doc.go` in each new package
- [ ] T003 [P] Create `backend/sqlc.yaml` with the `pgx/v5` driver and three generated packages (`identity`, `tenancy`, `platform`) pointing to `backend/db/queries/<module>/` and `backend/db/migrations/` (research R10)
- [ ] T004 [P] Create `docker-compose.yml` at the root with PostgreSQL 16 (healthcheck) and Mailpit (SMTP 1025, UI 8025), plus `.env.example` with placeholders and no real secrets (quickstart §2)
- [ ] T005 [P] Create `backend/Makefile` with targets `fmt`, `vet`, `test`, `test-integration` (`-tags=integration`), `migrate-up`, `migrate-down`, `sqlc`, `openapi-check` (quickstart §3 and §6)
- [ ] T006 [P] Create `backend/db/provision/roles.sql` that creates `compra_owner` (schema owner) and `compra_app` (`LOGIN NOSUPERUSER NOBYPASSRLS`, DML only) with no embedded password (quickstart §2, data-model §5)
- [x] T007 [P] Create `docs/adr/0001-opaque-session-on-server.md` (ADR-0001: opaque session instead of JWT, research R3; Constitution XV)
- [x] T008 [P] Create `docs/adr/0002-tenant-isolation-scope-rls.md` (ADR-0002: typed `Scope` and RLS with `FORCE`, research R5)
- [ ] T009 [P] Create `scripts/check-openapi.sh` that compares `backend/api/openapi.yaml` with `specs/001-identity-tenancy/contracts/identity-tenancy.openapi.yaml` and fails if they diverge; copy the contract to `backend/api/openapi.yaml`
- [ ] T010 [P] Create the web application in `frontend/` with Vite + React 19 + TypeScript in `strict` mode (`frontend/package.json`, `frontend/tsconfig.json`, `frontend/vite.config.ts`)
- [ ] T011 [P] Configure Tailwind CSS and shadcn/ui in `frontend/components.json`, `frontend/src/index.css` and `frontend/tailwind.config.ts` (rule `frontend-react.mdc`)

---

## Phase 2: Foundation (blocking prerequisites)

**Purpose**: common infrastructure that ALL stories use. No story starts before this phase.

**⚠️ CRITICAL**: no story task starts before this phase's checkpoint.

### 2.1 Configuration, errors and HTTP

- [ ] T012 Implement `backend/internal/platform/config/config.go` that reads environment variables (`DATABASE_URL`, `APP_ORIGIN`, `TRUSTED_PROXIES`, `SMTP_ADDR`, `SMTP_FROM`, `SMTP_USER`, `SMTP_PASS`, `LISTEN_ADDR`, argon2id parameters), validates at startup and never logs secrets (quickstart §2)
- [ ] T013 [P] Implement `backend/internal/platform/clock/clock.go` with a `Clock` interface, the system implementation and a `FakeClock` for deterministic tests
- [ ] T014 [P] Implement `backend/internal/platform/errs/codes.go` with all the codes from the spec catalog, including `IDEMPOTENCY_KEY_REUSED`, `REQUEST_ORIGIN_REJECTED` and `INTERNAL_ERROR`, HTTP mapping and an `AppError` type with per-field `details`
- [ ] T015 Implement `backend/internal/platform/httpx/errors.go` that writes the `{error:{code,message,request_id,details}}` envelope and never exposes internal details (FR-066, AC-T.1); depends on T014
- [ ] T016 [P] Implement `backend/internal/platform/httpx/middleware.go` with `X-Request-ID` (generates or propagates), structured logging with `slog`, panic recovery into `INTERNAL_ERROR` and a filter for sensitive attributes (password, token, cookie, `Authorization`) (FR-052, FR-069, Constitution XIII)
- [ ] T017 [P] Implement `backend/internal/platform/httpx/origin.go` that rejects unsafe methods carrying a cookie when `Origin` is neither `APP_ORIGIN` nor `Sec-Fetch-Site: same-origin` (research R4), with a unit test in `backend/internal/platform/httpx/origin_test.go` (accepts a valid origin and `same-origin`; rejects missing, invalid and `null`)
- [ ] T018 [P] Implement `backend/internal/platform/httpx/clientip.go` that resolves the source IP using `TRUSTED_PROXIES` and ignores `X-Forwarded-For` by default (research R13)
- [ ] T019 [P] Implement `backend/internal/platform/metrics/metrics.go` with atomic counters (latency per route as sum and count, errors per code, login failures, lockouts, email send failures) and `GET /metrics` in Prometheus text format (research R18)
- [ ] T020 Implement `backend/internal/platform/httpx/health.go` with `GET /healthz` and `GET /readyz`; `readyz` pings the database and checks the role (depends on T021)
- [ ] T021 Implement `backend/internal/platform/httpx/cookies.go` with the `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`) and read and removal helpers (FR-014, research R3)

### 2.2 Tenant scope and database

- [ ] T022 [P] Implement `backend/internal/platform/tenantctx/scope.go` with `Scope{companyID, storeID}`, unexported fields, restricted constructors, `IsZero()` and `ErrNoTenantContext` (research R5, FR-048)
- [ ] T023 Implement `backend/internal/platform/db/pool.go` with `pgxpool` from `DATABASE_URL` and a startup guard that refuses to start if the role is `SUPERUSER` or has `BYPASSRLS` (research R5)
- [ ] T024 Implement `backend/internal/platform/db/tx.go` with `WithScope(ctx, pool, scope, userID, fn)`: opens a transaction, applies `set_config('app.company_id' | 'app.user_id', ..., true)` and commits or rolls back (data-model §5; depends on T022, T023)
- [ ] T025 [P] Implement `backend/internal/platform/history/history.go` with the `state_history` write in the same transaction, validating `entity_type` and `actor_type` (data-model §1.8, FR-062) — cite `data-model.md` `state_history.entity_type`, `data-model.md` `state_history.actor_type`
- [ ] T026 [P] Implement `backend/internal/platform/audit/writer.go` with the `audit_events` write, a closed catalog of `event_type` and an allowlist of `details` per type (data-model §4). Truncates `user_agent` to 256 characters. Cite `data-model.md` `audit_events.actor_type`, `data-model.md` `audit_events.details`, `data-model.md` `audit_events.user_agent`
- [ ] T027 [P] Implement `backend/internal/platform/audit/catalog.go` with the `event_type` list from data-model §4 and a test that no type outside it is accepted (FR-063). Cite `data-model.md` `audit_events.details`

### 2.3 Migrations (goose, Up and Down)

- [ ] T028 Create `backend/db/migrations/0001_identity_users_sessions_tokens.sql` with `users`, `sessions`, `one_time_tokens` and `rate_limit_counters`, including the partial `UNIQUE` on email restricted to non-deleted accounts (`WHERE state <> 'deleted'`), the logical-deletion `CHECK`s (`deleted_at` and `password_hash` consistent with `state`) and the active-token-per-purpose index. Cite `data-model.md` `users.email`, `data-model.md` `users.display_name`, `data-model.md` `users.password_hash`, `data-model.md` `users.state`, `data-model.md` `users.email_verified_at`, `data-model.md` `users.deleted_at`, `data-model.md` `users.id`, `data-model.md` `sessions.token_hash`, `data-model.md` `sessions.created_at`, `data-model.md` `sessions.user_id`, `data-model.md` `sessions.active_company_id`, `data-model.md` `sessions.expires_at`, `data-model.md` `sessions.last_used_at`, `data-model.md` `sessions.revoked_at`, `data-model.md` `one_time_tokens.token_hash`, `data-model.md` `one_time_tokens.user_id`, `data-model.md` `one_time_tokens.purpose`, `data-model.md` `one_time_tokens.target_email`, `data-model.md` `one_time_tokens.created_at`, `data-model.md` `one_time_tokens.expires_at`, `data-model.md` `one_time_tokens.consumed_at`, `data-model.md` `one_time_tokens.invalidated_at`, `data-model.md` `rate_limit_counters.bucket_key`, `data-model.md` `rate_limit_counters.window_start`, `data-model.md` `rate_limit_counters.hits`, `data-model.md` `rate_limit_counters.blocked_until`, `data-model.md` `rate_limit_counters.updated_at`
- [ ] T029 Create `backend/db/migrations/0002_tenancy_companies_stores_memberships.sql` with `companies`, `stores` (reference only) and `memberships`, including `UNIQUE (company_id, id)` on `stores` and a partial index for active memberships. Cite `data-model.md` `companies.id`, `data-model.md` `companies.name`, `data-model.md` `companies.state`, `data-model.md` `companies.deactivated_at`, `data-model.md` `companies.reactivation_deadline`, `data-model.md` `companies.deleted_at`, `data-model.md` `stores.id`, `data-model.md` `stores.company_id`, `data-model.md` `stores.created_at`, `data-model.md` `memberships.id`, `data-model.md` `memberships.company_id`, `data-model.md` `memberships.user_id`, `data-model.md` `memberships.role`, `data-model.md` `memberships.state`, `data-model.md` `memberships.removed_at`
- [ ] T030 Create `backend/db/migrations/0003_tenancy_invitations_idempotency.sql` with `invitations` (including `invitations_pending_uq`) and `idempotency_keys`. Cite `data-model.md` `invitations.id`, `data-model.md` `invitations.company_id`, `data-model.md` `invitations.email`, `data-model.md` `invitations.role`, `data-model.md` `invitations.token_hash`, `data-model.md` `invitations.state`, `data-model.md` `invitations.created_at`, `data-model.md` `invitations.created_by`, `data-model.md` `invitations.expires_at`, `data-model.md` `invitations.accepted_by`, `data-model.md` `invitations.accepted_at`, `data-model.md` `invitations.revoked_at`, `data-model.md` `idempotency_keys.user_id`, `data-model.md` `idempotency_keys.scope`, `data-model.md` `idempotency_keys.key`, `data-model.md` `idempotency_keys.request_hash`, `data-model.md` `idempotency_keys.company_id`, `data-model.md` `idempotency_keys.created_at`
- [ ] T031 Create `backend/db/migrations/0004_history_audit_append_only.sql` with `state_history` and `audit_events` and the trigger that blocks `UPDATE`, `DELETE` and `TRUNCATE` **without exception** (research R15). Cite `data-model.md` `state_history.id`, `data-model.md` `state_history.company_id`, `data-model.md` `state_history.entity_type`, `data-model.md` `state_history.entity_id`, `data-model.md` `state_history.previous_state`, `data-model.md` `state_history.new_state`, `data-model.md` `state_history.actor_type`, `data-model.md` `state_history.actor_user_id`, `data-model.md` `state_history.occurred_at`, `data-model.md` `audit_events.id`, `data-model.md` `audit_events.company_id`, `data-model.md` `audit_events.event_type`, `data-model.md` `audit_events.actor_type`, `data-model.md` `audit_events.actor_user_id`, `data-model.md` `audit_events.subject_id`, `data-model.md` `audit_events.details`, `data-model.md` `audit_events.origin_ip`, `data-model.md` `audit_events.user_agent`, `data-model.md` `audit_events.request_id`, `data-model.md` `audit_events.occurred_at`
- [ ] T032 Create `backend/db/migrations/0005_rls_policies.sql` with `ENABLE` and `FORCE ROW LEVEL SECURITY` and the read and write policies (`USING` and `WITH CHECK`) from data-model §5 for `companies`, `stores`, `memberships`, `invitations`, `state_history`, `audit_events` and `idempotency_keys`
- [ ] T033 [P] Write `backend/tests/integration/platform/migrations_test.go` that applies Up, Down and Up again on a real PostgreSQL (Constitution V, quickstart §3)
- [ ] T034 Write `backend/tests/integration/platform/rls_guard_test.go` that fails if any table with a `company_id` column lacks `relrowsecurity` and `relforcerowsecurity` (saas-multi-tenancy, Gate 1); depends on T032
- [ ] T035 Write `backend/tests/integration/platform/append_only_test.go` verifying that `UPDATE`, `DELETE` and `TRUNCATE` on `state_history` and `audit_events` always fail, including inside a company or account deletion transaction (AC-8.4, research R15)

### 2.4 Shared domain: password, tokens, permissions

- [ ] T036 [P] Implement `backend/internal/identity/domain/password/policy.go` with rules of 10 to 128 characters, a common-password list and not equal to the email, case-insensitive comparison and no Unicode normalization (FR-004, research R17)
- [ ] T037 [P] Create `backend/internal/identity/domain/password/commonlist.txt` and the loader embedded with `embed` (research R17)
- [ ] T038 Implement `backend/internal/identity/infrastructure/argon2/hasher.go` with argon2id, PHC format, 16-byte salt, 32-byte output, constant-time comparison, and a dummy hash to equalize timing (research R2, FR-005, AC-1.7) — cite `data-model.md` `users.password_hash`
- [ ] T039 [P] Implement `backend/internal/identity/domain/email.go` with normalization (trim and lowercase), format validation and a 254-character limit (FR-002) — cite `data-model.md` `users.email`
- [ ] T040 [P] Implement `backend/internal/identity/domain/tokens.go` with 256-bit generation (`crypto/rand`), SHA-256 of the token, purposes and lifetimes (verification 24 h, password reset 1 h, email change 24 h, invitation 7 days) — cite `data-model.md` `one_time_tokens.purpose`, `data-model.md` `one_time_tokens.expires_at`
- [ ] T041 Implement `backend/internal/identity/domain/user.go` with the user state machine (data-model §2.1) and display name validation (1 to 120 characters) — cite `data-model.md` `users.state`, `data-model.md` `users.display_name`, `data-model.md` `users.email_verified_at`
- [ ] T042 [P] Implement `backend/internal/tenancy/domain/roles.go` with the fixed roles (`owner`, `admin`, `operator`), the hierarchy and `ManageableRoles(actor)` (Administrator manages only Operator; Owner manages all) — cite `data-model.md` `memberships.role`
- [ ] T043 Implement `backend/internal/tenancy/domain/permissions.go` with the named permissions (`company:read`, `company:update`, `company:lifecycle`, `members:read`, `members:role`, `members:manage`, `invitations:manage`, `membership:leave`, `audit:read`) and the role matrix from the contract (field `x-permissions-matrix`) (FR-040, FR-041, FR-044); depends on T042
- [ ] T044 Implement `backend/internal/tenancy/domain/lifecycle.go` with the company, membership and invitation state machines (data-model §2.2 to §2.4) and the `INVALID_STATE_TRANSITION` error — cite `data-model.md` `companies.state`, `data-model.md` `memberships.state`, `data-model.md` `invitations.state`
- [ ] T045 Implement `backend/internal/tenancy/application/authorizer.go` that decides `Authorize(role, permission, targetRole?)` by consulting permissions and `ManageableRoles` (AC-4.1 to AC-4.5); depends on T043
- [ ] T046 Implement `backend/internal/platform/httpx/routes.go` with route registration that requires a permission or an explicit public declaration on every route, and denies by default (FR-041, AC-4.6)

### 2.5 Rate limiting, email and jobs

- [ ] T047 [P] Create `backend/db/queries/platform/ratelimit.sql` and implement `backend/internal/platform/ratelimit/limiter.go` with PostgreSQL counters, fixed window, progressive lockout with no permanent lockout, and keys using a hash of the email (research R13) — cite `data-model.md` `rate_limit_counters.hits`, `data-model.md` `rate_limit_counters.blocked_until`
- [ ] T048 [P] Implement `backend/internal/platform/mail/mailer.go` with the `Mailer` port and the `Message` type (Constitution XII)
- [ ] T049 [P] Implement `backend/internal/platform/mail/fake.go` with a `FakeMailer` that records messages and has `Flush` for tests (Constitution XII)
- [ ] T050 Implement `backend/internal/platform/mail/dispatcher.go` with asynchronous sending, bounded concurrency, per-send timeout, logs without tokens and a failure counter (research R9); depends on T048
- [ ] T051 [P] Implement `backend/internal/platform/mail/smtp.go` with a `net/smtp` adapter, mandatory STARTTLS and credentials from the environment (research R9); depends on T048
- [ ] T052 Implement `backend/internal/platform/jobs/scheduler.go` with `time.Ticker` and `pg_try_advisory_lock` per scheduled job name, so that only one instance runs at a time (research R12)

### 2.6 Public interfaces and composition

- [ ] T053 Implement `backend/internal/tenancy/public/public.go` re-exporting `Scope`, with the interfaces `Authorizer`, `ActiveCompanyReader`, `StoreOwnership`, `ReleaseMemberships` and `MembershipLookup` for the identity module (FR-053, FR-059, AC-T.5)
- [ ] T054 [P] Implement `backend/internal/identity/public/public.go` with the interfaces `Authenticator` (session → principal), `UserDirectory` (verified email and user state) and `InvitedUserCreator` (FR-053)
- [ ] T055 Implement `backend/cmd/api/main.go` (composition: config, pool, mailer, routes, middlewares, `/metrics`, health and starting the scheduled jobs with graceful shutdown) with no module routes yet; depends on T012 to T052
- [ ] T056 Write `backend/tests/contract/openapi_routes_test.go` that compares the registered routes with the contract operations and fails on a route without a declaration (FR-041, AC-4.6) and on an import of another module's internals (AC-T.5), and that every unsafe-method route rejects with `REQUEST_ORIGIN_REJECTED` a request carrying a session cookie and an invalid `Origin` (research R4, ADR-0001)

### 2.7 Frontend: base

- [ ] T057 [P] Implement `frontend/src/lib/api/client.ts` with `fetch` using `credentials: 'include'`, JSON and a typed `ApiError{code,message,details}` error (no business rules; rule `frontend-react.mdc`)
- [ ] T058 [P] Generate `frontend/src/lib/api/schema.d.ts` from `backend/api/openapi.yaml` with `openapi-typescript` and a `frontend/package.json` script `gen:api`
- [ ] T059 [P] Implement `frontend/src/routes/index.tsx` with React Router, a mobile-first layout, a skip-to-content link and route protection as UX only (FR-071)
- [ ] T060 [P] Implement composite shadcn components in `frontend/src/components/ui/` (`button`, `input`, `label`, `alert`, `table`, `dialog`, `select`) with errors associated with fields (FR-071)
- [ ] T061 [P] Configure Vitest in `frontend/vitest.config.ts` with tests of pure functions (`ApiError` mapping), with no dependencies outside the currently approved list

**Foundation checkpoint**: the API starts with `/healthz`, `/readyz` and `/metrics`; Up/Down migrations pass; the RLS guard passes; the frontend compiles. Stories can begin.

---

## Phase 3: Story 1 — Sign-up, verification and session (Priority P1) 🎯 MVP

**Objective**: a user signs up, verifies their email, logs in, logs out and ends sessions securely.
**Covers**: FR-001 to FR-008, FR-011 to FR-017, FR-068 (sign-up, login and verification), FR-070; AC-1.1 to AC-1.12, AC-T.4.

**Independent test**: sign up, verify, authenticate, fetch the account, end the session and try to reuse it.

### Story 1 tests (write first; they must fail)

- [ ] T062 [P] [US1] Unit test of the password policy (AC-1.3) in `backend/internal/identity/domain/password/policy_test.go`
- [ ] T063 [P] [US1] Unit test of email normalization and the user state machine (AC-1.2, AC-1.4) in `backend/internal/identity/domain/user_test.go`
- [ ] T064 [P] [US1] Unit test of tokens: hash, uniqueness and lifetime (AC-1.4) in `backend/internal/identity/domain/tokens_test.go`
- [ ] T065 [P] [US1] Integration test of sign-up neutrality: same response for a new and an existing email, a single user, notice sent to the existing one (AC-1.1, AC-1.2) in `backend/tests/integration/identity/signup_test.go`
- [ ] T066 [P] [US1] Integration test of verification: single use, 24 h expiry, `TOKEN_INVALID_OR_EXPIRED` (AC-1.4) in `backend/tests/integration/identity/verification_test.go`
- [ ] T067 [P] [US1] Integration test of login: identical responses between a nonexistent email and a wrong password, revoked session, and session expired by inactivity and by absolute limit (AC-1.6, AC-1.7, AC-1.9, AC-1.10, AC-1.11) in `backend/tests/integration/identity/session_test.go`
- [ ] T068 [P] [US1] Integration test of lockout: 5 failures from the same origin yield `AUTH_RATE_LIMITED`, expire on their own and do not block another origin (AC-1.8, FR-013) in `backend/tests/integration/identity/lockout_test.go`
- [ ] T069 [P] [US1] Integration test of a pending account: authenticates, fetches `/me` and resends verification, without creating a company (AC-1.5, FR-007) in `backend/tests/integration/identity/pending_test.go`
- [ ] T070 [P] [US1] Integration test of `PATCH /me` with a valid and an invalid name (AC-1.12, FR-008) in `backend/tests/integration/identity/account_test.go`
- [ ] T071 [P] [US1] Integration test that scans logs and audit rows generated by the story and fails if there is a password, token or cookie (FR-069, AC-T.2, SC-011 partial) in `backend/tests/integration/identity/no_secrets_test.go`

### Story 1 implementation

- [ ] T072 [P] [US1] Create `backend/db/queries/identity/users.sql` with insert, lookup by normalized email, state change, verification, name update and account read (`users.email`, `users.state`, `users.display_name`) — the email lookup and the uniqueness check ignore `deleted` accounts (FR-002) — cite `data-model.md` `users.email`, `data-model.md` `users.state`
- [ ] T073 [P] [US1] Create `backend/db/queries/identity/tokens.sql` with issuance (invalidating the active token of the same purpose), consumption, lookup by hash and expiry (`one_time_tokens.purpose`, `one_time_tokens.expires_at`) — cite `data-model.md` `one_time_tokens.purpose`, `data-model.md` `one_time_tokens.expires_at`
- [ ] T074 [P] [US1] Create `backend/db/queries/identity/sessions.sql` with creation, single lookup by hash validating inactivity and absolute limit, `last_used_at` update limited to 5 min, and revocation of one, of all, and of all except the current one (`sessions.token_hash`, `sessions.expires_at`, `sessions.revoked_at`) — cite `data-model.md` `sessions.token_hash`, `data-model.md` `sessions.expires_at`, `data-model.md` `sessions.revoked_at`
- [ ] T075 [US1] Implement `backend/internal/identity/infrastructure/postgres/user_repository.go` implementing the repository port, `tenantctx`-free (the user is global) and with a transaction carrying `app.user_id` (depends on T072, T073, T074)
- [ ] T076 [US1] Implement `backend/internal/identity/application/signup.go`: normalizes, validates, creates a pending user and a verification token, sends the email; for an existing email it sends a notice and writes an audit record, keeping the same response and the same timing (FR-001, FR-003, FR-006, AC-1.1, AC-1.2, AC-1.3, research R15); depends on T075
- [ ] T077 [US1] Implement `backend/internal/identity/application/verify_email.go`: consumes the token, changes the state to `active` with history and audit (FR-054, AC-1.4); depends on T075
- [ ] T078 [US1] Implement `backend/internal/identity/application/resend_verification.go` with a limit of 1 per 60 s and 5 per day, invalidation of the previous token and for pending accounts only (FR-006, AC-1.5); depends on T075
- [ ] T079 [US1] Implement `backend/internal/identity/application/login.go` with the three limits (account and origin, origin, account as a signal), argon2id with a dummy hash, session creation and automatic selection when there is exactly one active membership via `MembershipLookup` (FR-011, FR-012, FR-013, FR-039, AC-1.6 to AC-1.8); depends on T075, T047
- [ ] T080 [US1] Implement `backend/internal/identity/application/sessions.go` with logout, revocation of all sessions and the audit events `auth.logout` and `auth.sessions_revoked_all` (FR-016, FR-017, AC-1.9, AC-1.11); depends on T075
- [ ] T081 [US1] Implement `backend/internal/identity/application/account.go` with the `/me` read and a name update restricted to an active user (FR-008, AC-1.12); depends on T075
- [ ] T082 [US1] Implement `backend/internal/identity/infrastructure/session_authenticator.go` that validates the session in a single query per request, revalidating user state, membership and active company (FR-014, FR-015, BR-005), and implements `identity/public.Authenticator`; depends on T074
- [ ] T083 [US1] Implement `backend/internal/identity/transport/http/auth_handlers.go` with `POST /api/v1/auth/signup`, `POST /api/v1/auth/email-verification/confirm`, `POST /api/v1/auth/sessions`, `DELETE /api/v1/auth/sessions`, `POST /api/v1/auth/sessions/revoke-all` and `POST /api/v1/me/email-verification/resend`, with input validation (FR-067) and a standardized error (FR-066)
- [ ] T084 [US1] Implement `backend/internal/identity/transport/http/account_handlers.go` with `GET /api/v1/me` and `PATCH /api/v1/me`
- [ ] T085 [P] [US1] Create templates for the verification email, the duplicate sign-up notice and the security notice in `backend/internal/identity/mailtemplates/`, with no password and a single-use link (FR-070, AC-T.4)
- [ ] T086 [US1] Register the story 1 routes in `backend/cmd/api/main.go` with the rate-limit policies `signup`, `login`, `token-attempts` and `resend-verification` (FR-068); depends on T083, T084
- [ ] T087 [US1] Register login failure, lockout and sign-up metrics in `backend/internal/identity/application/metrics.go` (Constitution XIII); depends on T019

### Story 1 frontend

- [ ] T088 [P] [US1] Implement `frontend/src/features/auth/SignUpPage.tsx` with labels, per-field errors and a neutral confirmation (FR-071, AC-1.2)
- [ ] T089 [P] [US1] Implement `frontend/src/features/auth/VerifyEmailPage.tsx` that reads the token from the URL and shows the result with accessible focus (FR-071)
- [ ] T090 [P] [US1] Implement `frontend/src/features/auth/LoginPage.tsx` with a neutral message for credentials and for `AUTH_RATE_LIMITED` (FR-012, FR-071)
- [ ] T091 [US1] Implement `frontend/src/features/auth/session.ts` with the current account query, logout and a pending-account notice with a resend button (AC-1.5); depends on T057

**Story 1 checkpoint**: sign-up, verification, login, logout and session work and pass T062 to T071.

---

## Phase 4: Story 2 — Company creation (Priority P1)

**Objective**: a verified user creates a company, becomes Owner and the company becomes active in the session.
**Covers**: FR-022 to FR-026, FR-023 (idempotency), FR-027 (no store management); AC-2.1 to AC-2.8, AC-1.5 (creation blocked).

**Independent test**: with a verified user, create a company, confirm the role and the active company; repeat with the same key.

### Story 2 tests

- [ ] T092 [P] [US2] Unit test of company name validation (1 to 120 characters, not only spaces) (AC-2.4) in `backend/internal/tenancy/domain/company_test.go`
- [ ] T093 [P] [US2] Integration test: creation by an active user creates an `active` company, an `owner` membership and the active company in the session; a pending user receives `AUTH_EMAIL_NOT_VERIFIED` (AC-1.5, AC-2.1) in `backend/tests/integration/tenancy/create_company_test.go`
- [ ] T094 [P] [US2] Integration test of atomicity: a failure after inserting the company leaves no row behind (AC-2.2) in `backend/tests/integration/tenancy/create_company_atomic_test.go`
- [ ] T095 [P] [US2] Integration test of idempotency: sequential and parallel resubmission creates a single company; the same key with a different body yields `IDEMPOTENCY_KEY_REUSED`; no key yields `VALIDATION_FAILED` (AC-2.3, FR-023) in `backend/tests/integration/tenancy/idempotency_test.go`
- [ ] T096 [P] [US2] Integration test of multiple companies per user and of opaque, non-sequential identifiers (AC-2.5, AC-2.7, FR-024) in `backend/tests/integration/tenancy/multi_company_test.go`
- [ ] T097 [P] [US2] Integration test that no store is created and no store operation is exposed (AC-2.6, FR-027) in `backend/tests/integration/tenancy/no_store_test.go`
- [ ] T098 [P] [US2] Integration test of name editing: Owner and Administrator change and audit it; Operator receives `PERMISSION_DENIED` (AC-2.8, FR-025) in `backend/tests/integration/tenancy/update_company_test.go`

### Story 2 implementation

- [ ] T099 [P] [US2] Create `backend/db/queries/tenancy/companies.sql` with insert, read and name update within the scope (`companies.name`, `companies.state`) — cite `data-model.md` `companies.name`, `data-model.md` `companies.state`
- [ ] T100 [P] [US2] Create `backend/db/queries/tenancy/memberships.sql` with insert and read of the user's own membership (`memberships.role`, `memberships.state`) — cite `data-model.md` `memberships.role`, `data-model.md` `memberships.state`
- [ ] T101 [P] [US2] Create `backend/db/queries/tenancy/idempotency.sql` with insert using `ON CONFLICT` and read by key (`idempotency_keys.key`, `idempotency_keys.scope`, `idempotency_keys.request_hash`) — cite `data-model.md` `idempotency_keys.key`, `data-model.md` `idempotency_keys.scope`, `data-model.md` `idempotency_keys.request_hash`
- [ ] T102 [US2] Implement `backend/internal/tenancy/infrastructure/postgres/company_repository.go` that creates a company with an opaque identifier (FR-024), an `owner` membership, an idempotency key and history in the same transaction. Generates the `id` before the `INSERT` and sets `app.company_id` before writing, so that the `WITH CHECK` policy passes (data-model §5; depends on T099 to T101, T024)
- [ ] T103 [US2] Implement `backend/internal/tenancy/application/create_company.go` with validation, idempotency by body hash, the `company.created` audit event and setting the active company in the session (FR-022, FR-023, AC-2.1, AC-2.3); depends on T102
- [ ] T104 [US2] Implement `backend/internal/tenancy/application/update_company.go` with a name change authorized by the `Authorizer`, and the `company.updated` audit event with `name_from` and `name_to` (AC-2.8); depends on T045, T102
- [ ] T105 [US2] Implement `backend/internal/tenancy/transport/http/company_handlers.go` with `POST /api/v1/companies` (requires `Idempotency-Key`), `GET /api/v1/company` and `PATCH /api/v1/company`, with the permissions declared on the route (FR-041)
- [ ] T106 [US2] Register the story 2 routes in `backend/cmd/api/main.go` and in the contract `backend/api/openapi.yaml` (`scripts/check-openapi.sh` must pass); depends on T105

### Story 2 frontend

- [ ] T107 [P] [US2] Implement `frontend/src/features/companies/CreateCompanyPage.tsx` generating one `Idempotency-Key` per attempt, with per-field errors (FR-071)
- [ ] T108 [P] [US2] Implement `frontend/src/features/companies/CompanyNameForm.tsx` visible only to Owner and Administrator, as UX (authorization is the backend's)

**Story 2 checkpoint**: creating and editing a company work, with idempotency, and T092 to T098 pass.

---

## Phase 5: Story 3 — Isolation between companies and active company (Priority P1)

**Objective**: one company's data is never accessible by another; a multi-company user chooses the active company.
**Covers**: FR-038, FR-045 to FR-053; AC-3.1 to AC-3.9, AC-5.13 ("my companies" listing); SC-002.

**Independent test**: two companies with distinct users, with cross-company read, write, deletion and listing.

### Story 3 tests

- [ ] T109 [P] [US3] Unit test of `Scope`: zero value rejected, no construction outside the restricted constructors (AC-3.6, FR-048) in `backend/internal/platform/tenantctx/scope_test.go`
- [ ] T110 [P] [US3] Integration test of isolation between two companies: cross-company read, change, deletion and listing return `RESOURCE_NOT_FOUND` or an empty list with no foreign data (AC-3.1, FR-047, SC-002) in `backend/tests/integration/tenancy/isolation_test.go`
- [ ] T111 [P] [US3] Integration test that a `company_id` sent in the path, query, body or header is ignored for authorization (AC-3.2, FR-046) in `backend/tests/integration/tenancy/client_tenant_test.go`
- [ ] T112 [P] [US3] Integration test of `AUTH_COMPANY_NOT_SELECTED` with more than one company, and of selecting a company without membership resulting in `RESOURCE_NOT_FOUND` (AC-3.3, AC-3.4) in `backend/tests/integration/tenancy/active_company_test.go`
- [ ] T113 [P] [US3] Integration test of stores: an entity referencing another company and a store context from another company are rejected, with two synthetic companies and two synthetic stores (AC-3.5, FR-049, FR-050) in `backend/tests/integration/tenancy/store_scope_test.go`
- [ ] T114 [P] [US3] Integration test of failing closed without a company context, including in an internal job (AC-3.6, FR-051) in `backend/tests/integration/tenancy/fail_closed_test.go`
- [ ] T115 [P] [US3] Integration test of revalidation: removing a membership or changing a role takes effect on the next request and clears the session's active company (AC-3.7, FR-015) in `backend/tests/integration/tenancy/revalidation_test.go`
- [ ] T116 [P] [US3] Integration test of correlation: logs and metrics of scoped operations carry `request_id` and `company_id` with no secrets (AC-3.8, FR-052) in `backend/tests/integration/platform/correlation_test.go`
- [ ] T117 [P] [US3] Integration test of post-login routing with 0, 1 and N memberships (AC-3.9, FR-039) in `backend/tests/integration/tenancy/post_login_test.go`
- [ ] T118 [P] [US3] Integration test of `GET /me/companies` with pagination and only companies with an active membership and a role (AC-5.13) in `backend/tests/integration/tenancy/my_companies_test.go`

### Story 3 implementation

- [ ] T119 [P] [US3] Create `backend/db/queries/tenancy/active_company.sql` with a read of the user's active membership in the company and a cursor-paginated listing of "my companies" (`memberships.state`, `memberships.role`) — cite `data-model.md` `memberships.state`, `data-model.md` `memberships.role`
- [ ] T120 [P] [US3] Create `backend/db/queries/tenancy/stores.sql` with insert and read of a store reference, with no endpoints (`stores.company_id`) — cite `data-model.md` `stores.company_id`
- [ ] T121 [US3] Implement `backend/internal/tenancy/transport/http/scope_middleware.go` that resolves the `Scope` from the principal and `sessions.active_company_id`, validates the active membership and company state, clears the active company if the membership was removed and responds `AUTH_COMPANY_NOT_SELECTED` or `COMPANY_NOT_ACTIVE` (FR-015, FR-045); depends on T119
- [ ] T122 [US3] Implement `backend/internal/tenancy/application/select_active_company.go` that validates the membership, applies the deactivated-company rule (Owner only, BR-010) and writes `company.session_selected` (FR-038, AC-3.4); depends on T119
- [ ] T123 [US3] Implement `backend/internal/tenancy/application/my_companies.go` with a cursor-paginated listing of the companies with an active membership (AC-5.13); depends on T119
- [ ] T124 [US3] Implement `backend/internal/tenancy/public/store_ownership.go` that checks whether a store belongs to the `Scope`'s company, via `stores` (FR-050); depends on T120
- [ ] T125 [US3] Implement `backend/internal/tenancy/infrastructure/postgres/membership_lookup.go` that implements `MembershipLookup` for the identity module (AC-3.9); depends on T119
- [ ] T126 [US3] Implement `backend/internal/tenancy/transport/http/selection_handlers.go` with `PUT /api/v1/session/active-company` and `GET /api/v1/me/companies`; depends on T122, T123
- [ ] T127 [US3] Create `backend/tests/integration/fixtures/fixtures.go` creating synthetic users, companies, memberships and stores via internal APIs, for tests only (AC-3.5, SC-002)
- [ ] T128 [US3] Register the story 3 routes and the scope middleware in `backend/cmd/api/main.go`; depends on T121, T126

### Story 3 frontend

- [ ] T129 [P] [US3] Implement `frontend/src/features/companies/CompanySwitcher.tsx` with the list of the user's companies, keyboard selection and visible focus (AC-3.4, FR-071)
- [ ] T130 [P] [US3] Implement `frontend/src/features/companies/SelectCompanyPage.tsx` for a user with several companies, and an empty state with actions to create or accept an invitation (FR-039)
- [ ] T131 [US3] Handle `AUTH_COMPANY_NOT_SELECTED` and `COMPANY_NOT_ACTIVE` in `frontend/src/lib/api/client.ts`, redirecting to company selection; depends on T057

**Story 3 checkpoint**: isolation between companies proven by T109 to T118. This is the MVP's security gate.

---

## Phase 6: Story 4 — Roles and permissions (Priority P1)

**Objective**: each role performs only what the matrix allows, in the company in question; role changes follow the rules.
**Covers**: FR-035, FR-040 to FR-044; AC-4.1 to AC-4.7.

**Independent test**: run each operation with each role, through the API and without going through the UI.

### Story 4 tests

- [ ] T132 [P] [US4] Unit test of the permission matrix: every cell of the "Matrix for this feature" table (AC-4.1, AC-4.2) in `backend/internal/tenancy/domain/permissions_test.go`
- [ ] T133 [P] [US4] Unit test of `ManageableRoles` and of the role change rule: cannot change one's own role and only Owner can change (AC-4.2, AC-4.3, AC-4.4, FR-043) in `backend/internal/tenancy/domain/roles_test.go`
- [ ] T134 [P] [US4] Integration test of per-company roles: Owner in company A and Operator in company B gain no cross-company privilege (AC-4.5, FR-042) in `backend/tests/integration/tenancy/roles_per_company_test.go`
- [ ] T135 [P] [US4] Integration test of Operator denied on every write operation, calling the API directly (AC-4.1, FR-041) in `backend/tests/integration/tenancy/operator_denied_test.go`
- [ ] T136 [P] [US4] Integration test that a demotion from Administrator to Operator takes effect on the next request (AC-4.7, FR-015) in `backend/tests/integration/tenancy/role_change_effect_test.go`
- [ ] T137 [P] [US4] Integration test of promotion to Owner requiring a password (without a password: `AUTH_INVALID_CREDENTIALS`) (AC-4.4, FR-021) in `backend/tests/integration/tenancy/promote_owner_test.go`

### Story 4 implementation

- [ ] T138 [US4] Implement `backend/internal/tenancy/domain/role_change.go` with the role change rule (Owner only, never one's own, promotion requires a confirmed password) (AC-4.4); depends on T042, T043
- [ ] T139 [US4] Implement `backend/internal/tenancy/infrastructure/postgres/membership_repository.go` with `ChangeRole`, `LockCompany` (`SELECT ... FOR UPDATE`) and `CountActiveOwners` (research R6) — cite `data-model.md` `memberships.role`
- [ ] T140 [US4] Implement `backend/internal/tenancy/application/change_role.go` with password verification when promoting to Owner, the `membership.role_changed` audit event with `role_from` and `role_to`, and the last-Owner rule (FR-037); depends on T138, T139
- [ ] T141 [US4] Implement `backend/internal/tenancy/transport/http/member_handlers.go` with `PATCH /api/v1/company/members/{membershipId}` (permission `members:role`); depends on T140
- [ ] T142 [US4] Register the role change route in `backend/cmd/api/main.go` and update `backend/api/openapi.yaml`; depends on T141

### Story 4 frontend

- [ ] T143 [P] [US4] Implement `frontend/src/features/members/ChangeRoleDialog.tsx` visible only to Owner, with a password field when promoting and per-field errors (FR-021, FR-071)

**Story 4 checkpoint**: the permission matrix is verified by T132 to T137 and by the contract check T056.

---

## Phase 7: Story 5 — Invitations and member management (Priority P2)

**Objective**: bring people into the company with named invitations and manage who has access.
**Covers**: FR-028 to FR-037, FR-039 (already in story 3), FR-068 (acceptance); AC-5.1 to AC-5.14, AC-4.3.

**Independent test**: invite, accept (existing and new user), list, remove, leave; try to remove the last Owner.

### Story 5 tests

- [ ] T144 [P] [US5] Integration test of invitation issuance with role rules and `ALREADY_MEMBER` (AC-5.1, AC-5.7, AC-4.2) in `backend/tests/integration/tenancy/invitations_test.go`
- [ ] T145 [P] [US5] Integration test of reissuance that revokes the previous invitation and of expired, revoked, used or forged tokens (AC-5.2, AC-5.6, AC-5.8) in `backend/tests/integration/tenancy/invitation_tokens_test.go`
- [ ] T146 [P] [US5] Integration test of acceptance by an active user with a verified email equal to the invited one; a pending user cannot accept; a different email yields `EMAIL_MISMATCH` (AC-5.3, AC-5.5, FR-007, FR-031) in `backend/tests/integration/tenancy/invitation_accept_test.go`
- [ ] T147 [P] [US5] Integration test of sign-up via the invitation link with the account born active (AC-5.4, FR-032) in `backend/tests/integration/tenancy/invitation_signup_test.go`
- [ ] T148 [P] [US5] Integration test of listing members and invitations without tokens, visible to Owner and Administrator and denied to Operator (AC-5.9, FR-034) in `backend/tests/integration/tenancy/members_list_test.go`
- [ ] T149 [P] [US5] Integration test of removal with immediate effect, including for ongoing sessions, preserving the data created by the member (AC-5.10, FR-036) in `backend/tests/integration/tenancy/member_removal_test.go`
- [ ] T150 [P] [US5] Integration test of voluntary leaving (AC-5.11) and of last-Owner concurrency with two simultaneous transactions (AC-5.12, FR-037, SC-007) in `backend/tests/integration/tenancy/last_owner_concurrency_test.go`
- [ ] T151 [P] [US5] Integration test of invitation expiry after 7 days by the scheduled job (BR-008, data-model §2.4) in `backend/tests/integration/tenancy/invitation_expiry_test.go`
- [ ] T152 [P] [US5] Integration test of the attempt limit on invitation acceptance with `AUTH_RATE_LIMITED` (AC-5.14, FR-068) in `backend/tests/integration/tenancy/token_ratelimit_test.go`

### Story 5 implementation

- [ ] T153 [P] [US5] Create `backend/db/queries/tenancy/invitations.sql` with issuance, revocation of the pending one by email, lookup by hash, acceptance, listing of pending ones and expiry (`invitations.state`, `invitations.token_hash`, `invitations.expires_at`, `invitations.role`) — cite `data-model.md` `invitations.state`, `data-model.md` `invitations.token_hash`, `data-model.md` `invitations.expires_at`, `data-model.md` `invitations.role`
- [ ] T154 [P] [US5] Create `backend/db/queries/tenancy/members.sql` with paginated listing, removal, leaving and clearing `active_company_id` of the affected sessions (`memberships.state`, `sessions.active_company_id`) — cite `data-model.md` `memberships.state`, `data-model.md` `sessions.active_company_id`
- [ ] T155 [US5] Implement `backend/internal/tenancy/domain/invitation.go` with issuance, 7-day validity and invitation transitions (BR-008, FR-030); depends on T044
- [ ] T156 [US5] Implement `backend/internal/tenancy/application/invitations.go` with issuance (role rules by `ManageableRoles`), revocation, listing, acceptance (via `UserDirectory`) and the `membership.invitation_*` audit events (FR-029 to FR-033); depends on T153, T155, T045
- [ ] T157 [US5] Implement `backend/internal/identity/application/invited_signup.go` that implements `InvitedUserCreator`: creates an `active` user with `email_verified_at` and a password per the policy (FR-032); depends on T075, T036
- [ ] T158 [US5] Implement `backend/internal/tenancy/application/members.go` with listing without tokens, removal, leaving and the last-Owner rule with `LockCompany` (FR-035, FR-036, FR-037); depends on T139, T154
- [ ] T159 [US5] Implement `backend/internal/tenancy/jobs/invitation_expiry.go` that marks overdue invitations as `expired` via the scheduler job (data-model §2.4); depends on T052, T153
- [ ] T160 [US5] Implement `backend/internal/tenancy/transport/http/invitation_handlers.go` with `GET` and `POST /api/v1/company/invitations`, `DELETE /api/v1/company/invitations/{invitationId}`, `POST /api/v1/invitations/accept` and `POST /api/v1/invitations/signup`, with `x-rate-limit: token-attempts` on the public ones; depends on T156, T157
- [ ] T161 [US5] Extend `backend/internal/tenancy/transport/http/member_handlers.go` with `GET /api/v1/company/members`, `DELETE /api/v1/company/members/{membershipId}` and `POST /api/v1/company/membership/leave`; depends on T158
- [ ] T162 [P] [US5] Create the invitation email template (link, deadline, no password) in `backend/internal/tenancy/mailtemplates/invitation.go` (AC-T.4)
- [ ] T163 [US5] Register the story 5 routes in `backend/cmd/api/main.go` and update `backend/api/openapi.yaml`; depends on T160, T161

### Story 5 frontend

- [ ] T164 [P] [US5] Implement `frontend/src/features/invitations/InviteMemberForm.tsx` that offers only the roles the user can invite (UX; rule in the backend) (FR-071)
- [ ] T165 [P] [US5] Implement `frontend/src/features/invitations/AcceptInvitationPage.tsx` with authenticated-acceptance and link-sign-up branches (AC-5.3, AC-5.4)
- [ ] T166 [P] [US5] Implement `frontend/src/features/members/MembersTable.tsx` as an accessible table with cursor pagination and remove and leave actions (FR-071)

**Story 5 checkpoint**: T144 to T152 pass, and the last Owner is protected under concurrency.

---

## Phase 8: Story 6 — Password recovery and credentials (Priority P2)

**Objective**: recover access, change password and email securely.
**Covers**: FR-009, FR-010, FR-018 to FR-021; AC-6.1 to AC-6.8.

**Independent test**: request a password reset, complete it with a token, verify session revocation; change password and email.

### Story 6 tests

- [ ] T167 [P] [US6] Integration test of the password reset request with a neutral response and sending only to an existing email (AC-6.1, FR-018) in `backend/tests/integration/identity/password_reset_request_test.go`
- [ ] T168 [P] [US6] Integration test of completion: revokes all sessions, consumes the token, notifies and invalidates the old password (AC-6.2, FR-019, FR-020) in `backend/tests/integration/identity/password_reset_confirm_test.go`
- [ ] T169 [P] [US6] Integration test of an expired, used or superseded token (AC-6.3) and of a weak password that does not consume the token (AC-6.4) in `backend/tests/integration/identity/password_reset_tokens_test.go`
- [ ] T170 [P] [US6] Integration test of password change: keeps the current session, revokes the others, rejects a wrong current password without changing anything (AC-6.5, FR-010) in `backend/tests/integration/identity/password_change_test.go`
- [ ] T171 [P] [US6] Integration test of email change: requires a password and verification, keeps the old email valid until confirmed, notifies the old one and stays neutral when the new one already exists (AC-6.6, FR-009) in `backend/tests/integration/identity/email_change_test.go`
- [ ] T172 [P] [US6] Integration test of sensitive actions without a password: email change and promotion to Owner are rejected (AC-6.7, FR-021) in `backend/tests/integration/identity/sensitive_actions_test.go`
- [ ] T173 [P] [US6] Integration test of the reset and resend limit with `AUTH_RATE_LIMITED` (AC-6.8, FR-068) in `backend/tests/integration/identity/reset_ratelimit_test.go`

### Story 6 implementation

- [ ] T174 [P] [US6] Create `backend/db/queries/identity/credentials.sql` with password update, email update, session revocation except the current one, and token invalidation by purpose (`users.password_hash`, `users.email`, `one_time_tokens.target_email`) — cite `data-model.md` `users.password_hash`, `data-model.md` `users.email`, `data-model.md` `one_time_tokens.target_email`
- [ ] T175 [US6] Implement `backend/internal/identity/application/password_reset.go` with a neutral request (limits by email hash and origin, a new request invalidates the previous one) and completion (policy, consumption, total revocation and notification) (FR-018 to FR-020); depends on T174, T040
- [ ] T176 [US6] Implement `backend/internal/identity/application/password_change.go` with the current password, policy, revocation of the other sessions and notification (FR-010); depends on T174
- [ ] T177 [US6] Implement `backend/internal/identity/application/email_change.go` with the request (password, neutral response, token to the new one and notice to the old one) and confirmation (uniqueness recheck, change and notice) (FR-009); depends on T174
- [ ] T178 [US6] Implement `backend/internal/identity/transport/http/password_handlers.go` with the routes `POST /auth/password-reset/requests`, `POST /auth/password-reset/confirm`, `POST /me/password-change`, `POST /me/email-change` and `POST /me/email-change/confirm`; depends on T175 to T177
- [ ] T179 [P] [US6] Create templates for password reset, password change, email confirmation and the notice to the old email in `backend/internal/identity/mailtemplates/` (AC-T.4)
- [ ] T180 [US6] Register the story 6 routes in `backend/cmd/api/main.go` with limits `password-reset` and `token-attempts`; depends on T178

### Story 6 frontend

- [ ] T181 [P] [US6] Implement `frontend/src/features/auth/PasswordResetRequestPage.tsx` and `frontend/src/features/auth/PasswordResetConfirmPage.tsx` with a neutral message and per-field errors (FR-071)
- [ ] T182 [P] [US6] Implement `frontend/src/features/account/ChangePasswordForm.tsx` and `frontend/src/features/account/ChangeEmailForm.tsx` with password confirmation (FR-071)

**Story 6 checkpoint**: T167 to T173 pass, and responses are identical whether the email exists or not.

---

## Phase 9: Story 7 — Company and user lifecycle (Priority P3)

**Objective**: deactivate and reactivate companies, delete accounts and complete the logical deletion of companies safely, without removing data.
**Covers**: FR-054 to FR-061; AC-7.1 to AC-7.7.

**Independent test**: deactivate and reactivate a company; delete an account; simulate the end of the grace period, run the logical deletion and confirm that no data was removed.

### Story 7 tests

- [ ] T183 [P] [US7] Integration test of deactivation with a password: pending invitations revoked, non-Owners receive `COMPANY_NOT_ACTIVE` (AC-7.1, FR-056) in `backend/tests/integration/tenancy/deactivation_test.go`
- [ ] T184 [P] [US7] Integration test of reactivation within 30 days and impossibility after the deadline (AC-7.2, FR-057) in `backend/tests/integration/tenancy/reactivation_test.go`
- [ ] T185 [P] [US7] Integration test of logical deletion: the company becomes `deleted` with `deleted_at` and name preserved, memberships ended, users keep their other memberships, `state_history` and `company.deleted` written, and no scope, history or audit row removed (AC-7.3, FR-058, FR-060) in `backend/tests/integration/tenancy/company_deletion_test.go`
- [ ] T186 [P] [US7] Integration test of atomic and idempotent logical deletion: a failure midway leaves nothing partial, and repeating the scheduled job does not duplicate history (data-model §6) in `backend/tests/integration/tenancy/company_deletion_atomic_test.go`
- [ ] T187 [P] [US7] Integration test of account logical deletion: the row becomes `deleted` with `email` and `display_name` preserved and `password_hash` null, email free for a new sign-up, login refused as invalid credentials, sessions revoked, tokens invalidated, opaque author in history, `origin_ip` and `user_agent` retained and no row removed (AC-7.4, FR-055, FR-063, FR-065) in `backend/tests/integration/identity/account_deletion_test.go`
- [ ] T188 [P] [US7] Integration test of blocking for a sole Owner with `SOLE_OWNER_BLOCKS_DELETION` (AC-7.5) in `backend/tests/integration/identity/sole_owner_deletion_test.go`
- [ ] T189 [P] [US7] Unit test of invalid lifecycle transitions, with `INVALID_STATE_TRANSITION` and no side effects (AC-7.6) in `backend/internal/tenancy/domain/lifecycle_test.go`
- [ ] T190 [P] [US7] Integration test of logical deletion of accounts pending for more than 30 days: `deleted` row with data retained, credential revoked and email free for a new sign-up (AC-7.7) in `backend/tests/integration/identity/pending_cleanup_test.go`

### Story 7 implementation

- [ ] T191 [P] [US7] Create `backend/db/queries/tenancy/lifecycle.sql` with deactivation, reactivation and logical deletion of a company (`companies.state`, `companies.deactivated_at`, `companies.reactivation_deadline`, `companies.deleted_at`) — cite `data-model.md` `companies.state`, `data-model.md` `companies.deactivated_at`, `data-model.md` `companies.reactivation_deadline`, `data-model.md` `companies.deleted_at`
- [ ] T192 [US7] Implement `backend/internal/tenancy/application/lifecycle.go` with deactivation (password, invitations revoked, `active_company_id` cleared) and reactivation within the deadline, with history and audit (FR-056, FR-057); depends on T191, T044
- [ ] T193 [US7] Implement `backend/internal/tenancy/application/delete_company.go` that runs the data-model §6 flow in one transaction per company: locks the company, rechecks state and deadline, ends memberships with history, clears the sessions' `active_company_id`, sets `companies.deleted_at` and writes `state_history` and the `company.deleted` event, **without removing any data** (FR-058, FR-059); depends on T192, T024
- [ ] T194 [US7] Implement `backend/internal/tenancy/jobs/company_deletion.go` that applies logical deletion to companies deactivated beyond the deadline, one at a time, within the scope (saas-multi-tenancy Gate 2); depends on T193, T052
- [ ] T195 [US7] Implement `backend/internal/identity/application/delete_account.go` with password, sole-Owner blocking via `tenancy/public`, logical deletion (`users.state`, `users.deleted_at`, revocation of `users.password_hash`), session revocation, token invalidation, `ReleaseMemberships`, without removing data or altering history or audit (FR-055, FR-063, FR-065); depends on T075, T053
- [ ] T196 [US7] Implement `backend/internal/identity/jobs/pending_cleanup.go` that logically deletes accounts pending for more than 30 days, with the same transaction as account deletion (AC-7.7); depends on T052, T075
- [ ] T197 [US7] Implement `backend/internal/tenancy/transport/http/lifecycle_handlers.go` with `POST /api/v1/company/deactivation` and `POST /api/v1/company/reactivation`; and `backend/internal/identity/transport/http/deletion_handlers.go` with `POST /api/v1/me/deletion`; depends on T192, T195
- [ ] T198 [US7] Register the story 7 routes and scheduled jobs in `backend/cmd/api/main.go` and update `backend/api/openapi.yaml`; depends on T197, T194, T196

### Story 7 frontend

- [ ] T199 [P] [US7] Implement `frontend/src/features/companies/DeactivateCompanyDialog.tsx` and `frontend/src/features/companies/ReactivateCompanyBanner.tsx` with a visible deadline and for Owner only (FR-071)
- [ ] T200 [P] [US7] Implement `frontend/src/features/account/DeleteAccountForm.tsx` with password confirmation, explained consequences and a message for a sole Owner (FR-071)

**Story 7 checkpoint**: T183 to T190 pass; logical deletion is atomic, idempotent and removes no data.

---

## Phase 10: Story 8 — History and audit (Priority P3)

**Objective**: every state change and every sensitive action leaves an immutable trail that the responsible people can query.
**Covers**: FR-052, FR-062 to FR-065; AC-8.1 to AC-8.5.

**Independent test**: perform one action of each type, verify the record and try to alter it.

### Story 8 tests

- [ ] T201 [P] [US8] Integration test that every state change produces exactly one history record with UTC, previous state, new state and actor (AC-8.1, SC-006) in `backend/tests/integration/platform/history_test.go`
- [ ] T202 [P] [US8] Integration test that every sensitive action in the AC-8.2 list produces an event with no secrets (SC-006, SC-011) in `backend/tests/integration/platform/audit_test.go`
- [ ] T203 [P] [US8] Integration test that audit is visible only to Owner and Administrator of the company itself (AC-8.3, FR-064) in `backend/tests/integration/tenancy/audit_isolation_test.go`
- [ ] T204 [P] [US8] Integration test that an event of a deleted user keeps the opaque author, that no API response exposes their name or email and that the request origin is retained (AC-8.5, FR-063, FR-065) in `backend/tests/integration/identity/deleted_user_audit_test.go`

### Story 8 implementation

- [ ] T205 [P] [US8] Create `backend/db/queries/tenancy/audit.sql` with cursor-paginated listing by `(occurred_at, id)` within the scope (`audit_events.occurred_at`, `audit_events.company_id`) — cite `data-model.md` `audit_events.occurred_at`, `data-model.md` `audit_events.company_id`
- [ ] T206 [US8] Implement `backend/internal/tenancy/application/audit_query.go` with the active company's query, the `audit:read` permission and no events from other companies; depends on T205, T043
- [ ] T207 [US8] Implement `backend/internal/tenancy/transport/http/audit_handlers.go` with `GET /api/v1/company/audit-events`; depends on T206
- [ ] T208 [US8] Ensure that all sensitive actions from earlier stories call `platform/audit` and `platform/history` in the same transaction, checking against the AC-8.2 list (`backend/internal/platform/audit/coverage_test.go`)
- [ ] T209 [US8] Register the audit route in `backend/cmd/api/main.go` and in `backend/api/openapi.yaml`; depends on T207

### Story 8 frontend

- [ ] T210 [P] [US8] Implement `frontend/src/features/audit/AuditLogPage.tsx` as an accessible table with cursor pagination, without displaying sensitive data, visible to Owner and Administrator (FR-064, FR-071)

**Story 8 checkpoint**: T201 to T204 pass, and the immutability trigger (T035) remains valid.

---

## Phase 11: Polish and cross-cutting concerns

**Purpose**: closing, hardening and final validation.

- [ ] T211 [P] Calibrate the argon2id parameters so that login has p95 ≤ 800 ms in the target environment, in `backend/internal/identity/infrastructure/argon2/bench_test.go` (research R2, plan Performance)
- [ ] T212 [P] Write `backend/tests/integration/platform/no_secrets_logs_test.go` that scans the log output of the entire integration test run (SC-011, FR-069)
- [ ] T213 [P] Write `backend/tests/contract/ratelimit_declared_test.go` that fails if any public endpoint does not declare `x-rate-limit` (FR-068)
- [ ] T214 [P] Implement `backend/internal/platform/jobs/cleanup.go` with cleanup of expired sessions, tokens, counters and idempotency keys (research R12)
- [ ] T215 Run `go test -race ./...` and fix race conditions in the concurrency tests (T150, T095)
- [ ] T216 [P] Accessibility review of the frontend screens against FR-071 and AC-T.3: labels, visible focus, contrast and error messages (`frontend/src/features/**`)
- [ ] T217 Run the `specs/001-identity-tenancy/quickstart.md` §5 script end to end and record the results in `specs/001-identity-tenancy/quickstart.md` (results section)
- [ ] T218 Revalidate the post-implementation Constitution Check in `specs/001-identity-tenancy/plan.md` and update the spec's traceability matrix (SC-010)
- [ ] T219 [P] Run `scripts/check-openapi.sh`, `make vet`, `make test`, `make test-integration`, `tsc --noEmit` and the Vite build; fix any failure

---

## Dependencies and execution order

### Phase dependencies

- **Setup (phase 1)**: no dependency. Can start right away.
- **Foundation (phase 2)**: depends on setup and **blocks** all stories.
- **Stories (phases 3 to 10)**: depend on the foundation. In practice, the order is P1 → P2 → P3, because:
  - US2 needs login (US1);
  - US3 needs a company (US2);
  - US4 needs isolation (US3);
  - US5 needs roles (US4), mainly the last-Owner rule;
  - US6 is independent of the others, except for the session (US1);
  - US7 needs invitations and members (US5) and password change (US6);
  - US8 is cross-cutting and comes last, but the audit and history calls are already present from US1.
- **Polish (phase 11)**: depends on all the desired stories.

### Within each story

- Tests first, failing, and only then the implementation.
- SQLC queries and repositories before application services.
- Services before HTTP handlers.
- Frontend after the story's contract is stable in `backend/api/openapi.yaml`.

### Parallelism opportunities

- Phase 1: T003 to T011 in parallel.
- Phase 2: T013, T016 to T019 in parallel; T036 to T042 in parallel; T047, T048, T049, T051 in parallel; T057 to T061 in parallel.
- In each story, all tests marked `[P]` run in parallel.
- A story's frontend can start once its contract is published.

### Parallelism example: story 1

```text
# Tests in parallel (written before the implementation):
T062 password policy · T063 user and email · T064 tokens · T065 sign-up · T066 verification
T067 session · T068 lockout · T069 pending account · T070 name · T071 secrets in logs

# SQLC queries in parallel:
T072 users.sql · T073 tokens.sql · T074 sessions.sql
```

---

## Implementation strategy

### MVP first (recommended)

1. Phase 1 (setup) and phase 2 (foundation).
2. Phase 3 (US1): sign-up, verification, login and session.
3. Phase 4 (US2): company creation.
4. Phase 5 (US3): isolation between companies. **This is the safe MVP**: without verified isolation there is no delivery.
5. **Stop and validate** with quickstart §5.1 to §5.3 and tests T062 to T110.

### Incremental delivery

1. MVP (US1 to US3), validated.
2. US4 (roles) and US5 (invitations and members): enables teams.
3. US6 (password recovery): enables ongoing operation.
4. US7 and US8 (lifecycle, history and audit): close out LGPD compliance and traceability.
5. Polish and final validation.

### Open items before starting implementation

- ~~Approve the plan (`plan.md`)~~ **Done** on 2026-12-02, with the logical deletion of company and account.
- Accept ADR-0001 and ADR-0002 (written in `docs/adr/` with status *Proposed*; tasks T007 and T008 done).
- A future spec on retention and physical elimination of deleted companies' data, with legal validation (including on keeping name, email, IP and agent after the logical deletion of an account), before specs 006 and 007. Does not block this feature.

---

## Notes

- `[P]` tasks touch different files and have no dependency on an incomplete task.
- Each story has its own objective, independent test and checkpoint.
- Commit after each task or logical group of tasks.
- Avoid: vague tasks, two tasks editing the same file in parallel and dependencies between stories outside the order above.
