# Research: Identity & Tenancy (001)

**Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

This document resolves all open technical decisions of the plan. Each item follows the format
**Decision / Rationale / Alternatives**. Items marked **[APPROVAL]** add technology or
a dependency and depend on explicit approval (Constitution, Governance; `project.mdc`).

---

## R1. HTTP backend base

- **Decision**: Go 1.26 with the standard library (`net/http` with `ServeMux` by method and route pattern,
  `encoding/json`, `log/slog`, `context`). No web framework.
- **Rationale**: the local toolchain is already Go 1.26; `ServeMux` covers routing by method and
  path parameters. Zero dependencies to approve; aligned with Constitution III and XIV.
- **Alternatives**: chi, gin, echo. Rejected: they add a dependency without proportional gain for ~35
  operations.

## R2. Password hash

- **Decision**: **argon2id** via `golang.org/x/crypto/argon2` (**approved by the reviewer**). Initial
  parameters at the OWASP minimums (memory 19 MiB, `t=2`, `p=1`), to be reviewed with a performance test
  so that login stays within the 800 ms p95. Random 16-byte salt, 32-byte output,
  constant-time comparison (`crypto/subtle`). Stored format in the PHC standard:
  `$argon2id$v=19$m=<KiB>,t=<iter>,p=<par>$<salt-b64>$<hash-b64>`. The parameters live in the hash itself,
  allowing them to be raised later without a bulk migration.
- **Rationale**: OWASP first-choice recommendation for password hashing. The dependency
  `golang.org/x/crypto` is standard in the Go ecosystem and was explicitly approved.
- **Alternatives**: PBKDF2-HMAC-SHA256 with `crypto/pbkdf2` from the stdlib (accepted by OWASP, no dependency).
  It remained as a fallback alternative in case the dependency is withdrawn; the switch stays restricted to the
  hash adapter, since the format prefix identifies the algorithm.
- **Mandatory**: run a dummy hash when the email does not exist, to equalize the response
  time (AC-1.7, SC-005).

## R3. Session: opaque server-side token, not JWT

- **Decision**: session = random 256-bit token (`crypto/rand`) delivered in a
  `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`). The server persists only the
  **SHA-256** of the token (`sessions.token_hash`). Validation on every request (FR-015).
- **Rationale**: immediate revocation (FR-016/017, SC-004), role and state changes take effect on the
  next request (FR-015, BR-005), without dealing with JWT expiration. A database leak does not yield
  usable sessions (FR-069).
- **Alternatives**: stateless JWT. Rejected: revocation requires a blocklist, which cancels the gain and
  contradicts FR-015/SC-003. Will be recorded in **ADR-0001**.

## R4. CSRF protection

- **Decision**: for unsafe methods (`POST`, `PUT`, `PATCH`, `DELETE`) with a session cookie, require an
  `Origin` header equal to a configured origin, or `Sec-Fetch-Site: same-origin`. Otherwise,
  `REQUEST_ORIGIN_REJECTED` (403). `SameSite=Lax` cookie as a second layer.
- **Rationale**: without a CSRF token in the form, origin verification is sufficient for an SPA on the same
  origin as the API, with no extra state.
- **Alternatives**: synchronized CSRF token (more state, more code in the frontend).

## R5. Isolation between companies (multi-tenancy)

Three layers, all mandatory:

1. **`Scope` type (application)**: `tenancy/public` defines `Scope{companyID, storeID?}`. Only the
   authentication middleware, the task orchestrator, and the test context build a valid `Scope`. The
   repositories require `Scope` as a parameter; a zero-value `Scope` is rejected with the internal error
   `ErrNoTenantContext` (fails closed, FR-048).
2. **Always-filtered SQLC queries**: every company-scoped query includes `company_id = $n`
   (`database.mdc` rule). Code review and a lint test verify the absence of unfiltered queries
   (see R14 / tests).
3. **RLS in PostgreSQL (defense in depth)**: `ENABLE` + `FORCE ROW LEVEL SECURITY` on the company-scoped
   tables. Each transaction sets `set_config('app.company_id', ..., true)` and
   `set_config('app.user_id', ..., true)`. Without context, `current_setting(..., true)` becomes `NULL` and the
   policies return no rows (fails closed in the database too).
   - Application role **without** `SUPERUSER` and **without** `BYPASSRLS`. At startup, the process validates
     `pg_roles` and refuses to start if the role has these permissions (guard against misconfiguration,
     recommended in `saas-multi-tenancy`).
   - Migrations run with a separate owner role.
   - `memberships` policies also allow `user_id = app.user_id` for the "my
     companies" listing (FR-038), without exposing members of other companies.

- **Rationale**: Constitution II requires that leakage be impossible and covered by tests. The
  type layer prevents oversight in code; RLS prevents oversight in a hand-written query.
- **Alternatives**: application-only filtering (a forgotten `WHERE` leaks data); schema per tenant
  (high operational cost for the current stage, Constitution XIV). Recorded in **ADR-0002**.

## R6. Concurrency and "last Owner" (FR-037, SC-007)

- **Decision**: every role change, removal, leaving, and account deletion that may affect Owners
  starts with `SELECT ... FROM companies WHERE id = $1 FOR UPDATE`. This serializes member changes
  per company. Within the transaction, the active Owners are counted and only then is the change applied.
- **Rationale**: simple, correct under concurrency, no distributed lock.
- **Alternatives**: a `CHECK` constraint does not express the rule; a counting trigger is more complex and less
  readable. Concurrency test with two goroutines mandatory (SC-007).

## R7. Idempotency of company creation (FR-023, AC-2.3)

- **Decision**: `Idempotency-Key` header mandatory on `POST /api/v1/companies`. In the same transaction
  as the creation, `idempotency_keys(user_id, scope='create_company', key)` is inserted with
  `UNIQUE (user_id, scope, key)` and the created `company_id`. On conflict, the concurrent transaction waits for the
  commit and returns the company already created. If the body hash differs, `IDEMPOTENCY_KEY_REUSED` (409).
- **Rationale**: the `UNIQUE` constraint itself serializes the parallel requests; there is no
  intermediate `in_progress` state to handle.
- **Alternatives**: in-memory lock (does not work with more than one instance); `in_progress` state
  table (more code without gain).

## R8. Single-use tokens (verification, reset, email change, invitation)

- **Decision**: random 256-bit tokens, delivered by email; only the **SHA-256** is persisted.
  Comparison by the hash's primary key (no string comparison in the application). In `one_time_tokens`,
  one active token per (user, purpose): issuing a new token invalidates the previous one (FR-019, AC-5.2).
- **Rationale**: high entropy makes a slow hash unnecessary; hash in the database protects against data leakage
  (FR-069).
- **Alternatives**: store the token in plain text (forbidden by FR-069); HMAC with an application key (adds a
  secret to manage without relevant gain).

## R9. Email sending (port + adapter)

- **Decision**: port `application.Mailer` (Constitution XII). Production adapter: SMTP with
  stdlib `net/smtp` and mandatory STARTTLS; credentials via environment variables. Test adapter:
  in-memory fake that records messages. **Asynchronous** sending by an internal dispatcher with
  limited concurrency, per-send timeout, and logs without tokens.
- **Rationale**:
  - Asynchronous avoids a response-time difference between "email exists" and "does not exist" (SC-005).
  - No outbox table: do not persist tokens in plain text. If the process crashes before sending, the user
    can resend (allowed by FR-070).
  - No provider chosen in this phase: the provider is an operations decision, replaceable through the port.
- **Alternatives**: synchronous sending (leaks response time); outbox with encrypted token (more machinery
  for the current stage). Recorded as a trade-off in `plan.md`.
- **[APPROVED]** For local development, a capture SMTP server in a container (Mailpit) in the
  Docker composition. No additional Go package for email.

## R10. Data access: pgx/v5 + SQLC

- **Decision**: `github.com/jackc/pgx/v5` (driver and `pgxpool`) and **SQLC** generating typed code from
  explicit SQL, with one generated package per module. Transactions via a single helper that applies the scope
  context (R5).
- **Rationale**: required by Constitution V and by the `database.mdc` rule (SQLC; ORM forbidden without
  ADR). pgx is the most widely used native driver with SQLC.
- **[APPROVED]** `pgx/v5` (runtime dependency) and `sqlc` (generation tool, not part of the binary).
- **Alternatives**: `database/sql` + `lib/pq` (driver in maintenance mode); ORM (forbidden).

## R11. Versioned migrations

- **Decision**: **goose** (`github.com/pressly/goose/v3`), SQL migrations with `-- +goose Up` and
  `-- +goose Down`, embedded in the binary via `embed`.
- **Rationale**: reversible migrations (Constitution V; `database.mdc`), CLI and library in the same
  tool, no proprietary DSL.
- **[APPROVED]** goose (reviewer's choice).
- **Alternatives**: golang-migrate (equivalent; not chosen).

## R12. Periodic tasks without Redis or queue

- **Decision**: scheduled jobs in goroutines with `time.Ticker` inside the API process, protected by a
  PostgreSQL **advisory lock** (`pg_try_advisory_lock`), so that only one instance runs each
  job at a time. Jobs: expire invitations; delete pending accounts after 30 days; complete the logical deletion
  of companies after the reactivation period; clean up expired sessions, tokens, counters, and idempotency keys.
- **Rationale**: Constitution XIV forbids queues and Redis without proof of need; a database lock is
  sufficient for the expected volume.
- **Alternatives**: external scheduler (cron/Kubernetes CronJob) — possible in production, but adds
  infrastructure; remains as an operations option.

## R13. Rate limiting (FR-013, FR-068, Constitution VII)

- **Decision**: counters in PostgreSQL (`rate_limit_counters`), keys such as `login:acct:<sha256 of the
  normalized email>:<origin>`, `login:origin:<origin>`, `signup:origin:<origin>`, etc. Fixed window and
  temporary block with progressive backoff.
- **Rationale**: works with more than one instance, without Redis (Constitution XIV and `security.mdc`).
- **Alternatives**: local memory (not shared between instances); Redis (forbidden without ADR).
- **Origin**: client IP. Only uses `X-Forwarded-For` when the process is behind a proxy declared in
  configuration (`TRUSTED_PROXIES`); otherwise it uses the connection address.

### Initial limits (configurable)

| Operation | Initial rule |
|---|---|
| Login, per account and origin | 5 consecutive failures → 1 min block, doubling up to 15 min (no permanent block) |
| Login, per origin | 100 attempts / 15 min |
| Login, per account (distributed attack signal) | 50 failures / hour, temporary block |
| Sign-up, per origin | 10 / hour |
| Verification resend, per user | 1 / 60 s and 5 / day |
| Password reset, per email (hash) and per origin | 3 / hour per email; 10 / hour per origin |
| Invitation acceptance and token completion, per origin | 20 / 15 min |

Per-email counters are incremented even when the email does not exist, so that the
`AUTH_RATE_LIMITED` response does not reveal existence.

## R14. Tests

- **Decision**: standard `go test`. Unit tests for domain and application with fakes of the ports. Integration
  tests with **real PostgreSQL** (Constitution XI), in a Docker Compose service; run with
  `go test -tags=integration` and the `TEST_DATABASE_URL` variable. No `testcontainers-go`.
- **Mandatory**: two-company isolation on every resource (list, read, write, deletion);
  verification that every company-scoped table has RLS enabled with `FORCE` (test reads
  `pg_class`); last Owner concurrency; parallel idempotency; each lifecycle
  transition; absence of secrets in logs and events.
- No test dependency beyond the stdlib (Vitest is approved only for the frontend).

## R15. Audit and history: append-only writing

- **Decision**: tables `state_history` and `audit_events` with a trigger that **blocks** `UPDATE` and `DELETE`,
  **without exception**. There is no privacy session variable: neither the logical deletion of the company nor
  the account deletion alters or removes these rows.
- **Rationale**: immutability guaranteed in the database (Constitution X), no exceptions to audit.

## R16. Module structure and boundaries

- **Decision**: two domain modules, `identity` and `tenancy`, each with `domain`, `application`,
  `infrastructure/postgres`, `transport/http`, and `public`. Dependencies point inward. Modules
  communicate only through the `public` packages. Composition done in `cmd/api`.
- **Dependencies between modules** (no package cycles, since `public` does not import `application`):
  - `identity` → `tenancy/public`: check whether the user is the sole Owner (account deletion) and
    release memberships.
  - `tenancy` → `identity/public`: get the user's verified email (invitation acceptance) and the
    name/state for displaying members.
- **Foreign keys between modules** (`memberships.user_id → users.id`, `sessions.active_company_id →
  companies.id`) exist only for referential integrity. No module reads the internal tables of the
  other (Constitution I).

## R17. Common password list (FR-004)

- **Decision**: list embedded in the binary (versioned text file, no dependency), with the most
  common passwords in Portuguese and English. Case-insensitive comparison after trim. No Unicode
  normalization (NFKC) in this version, to avoid a dependency on `golang.org/x/text`; decision recorded.

## R18. Observability (Constitution XIII)

- **Decision**: structured logs with `log/slog` (JSON), with `request_id`, `company_id` when present, and
  a filter of sensitive attributes (password, token, cookie, `Authorization`). Essential metrics exposed at
  `GET /metrics` in Prometheus text format, implemented with stdlib atomic counters
  (latency per route as sum/count, errors by code, authentication failures, blocks, email
  sending failures). Health: `GET /healthz` (liveness) and `GET /readyz` (database ping and validation of the
  database role).
- **[APPROVAL]** if the team prefers `prometheus/client_golang`, the switch is local to the `metrics` package.

## R19. Store reference (FR-027, FR-050, AC-3.5)

- **Decision**: this feature only creates the `stores` table (`id`, `company_id NOT NULL`, `created_at`),
  with `UNIQUE (company_id, id)` and FK to `companies`. There are no endpoints, slug, name, or store rules —
  that is spec 002. The `storeID` context of the `Scope` is validated by `tenancy/public`.
- **Rationale**: AC-3.5 requires real validation of "store from another company" and Constitution II requires
  FK for integrity. A minimal table allows the two-company test with two stores without anticipating
  store management.
- **Alternative**: test table outside the production schema. Rejected: the test would stop validating the
  real constraint.

## R20. Logical deletion of company and account (FR-055, FR-058, FR-065)

- **Decision**:
  - **Deleted user (soft delete)**: `users` row kept with opaque `id`, `state = 'deleted'` and
    `deleted_at`. `email` and `display_name` **remain**; only `password_hash` is nulled (credential
    revoked). Memberships become `removed`, sessions are revoked and single-use tokens invalidated, without
    removing rows. Email uniqueness becomes partial (`WHERE state <> 'deleted'`), so the
    email can be reused in a new sign-up. Authentication queries and the API ignore `deleted`
    rows (login with a deleted email is the same as a nonexistent email, with a dummy hash, AC-1.7). Audit
    events and history **are not altered**: they keep the opaque `actor_user_id` and also `origin_ip` and
    `user_agent` (reviewer's decision; point to validate with legal).
  - **Deleted company (soft delete)**: a single transaction per company, executed by the `tenancy` job
    at the end of the reactivation period. Sets `state = 'deleted'` and `deleted_at`, ends the active
    memberships (with history), clears `active_company_id` of the company's sessions, and writes `state_history` and the
    `company.deleted` event. **No row is removed**: name, stores, invitations, idempotency keys,
    history, and audit remain.
  - **No purge contract**: there is no `CompanyPurger`. Other modules do not remove data; a `deleted`
    company never generates a `Scope`, so its data stays inaccessible through the application.
- **Rationale**: eliminates the immutability deviation (Constitution X), preserves data for a future
  tax or legal obligation, and leaves the retention and physical deletion decision to a later spec,
  with legal review.
- **Alternatives**: physical purge with tombstone (original decision, option A of Q1) — rejected by the reviewer
  for irreversibility and for the immutability deviation.
- **Accepted risk**: name, email, and IP retained with no defined period after deletion; handled in a future spec (see Assumptions in the spec).

## Approvals summary (all granted by the reviewer)

| Item | Type | State |
|---|---|---|
| `github.com/jackc/pgx/v5` | Runtime dependency | **Approved** |
| `sqlc` | Generation tool (not part of the binary) | **Approved** |
| `github.com/pressly/goose/v3` | Migration tool | **Approved** (reviewer's choice: goose, not golang-migrate) |
| Mailpit in Docker Compose | Development tool (email capture) | **Approved** |
| `golang.org/x/crypto` (argon2id for password hashing) | Runtime dependency | **Approved** (reviewer's choice: argon2id, not PBKDF2) |
| Frontend: Vite, React, TypeScript, Tailwind CSS, shadcn/ui, React Router, Vitest, typed client generated from OpenAPI | Frontend stack | **Approved** |
| `prometheus/client_golang` (alternative to manual metrics) | Optional dependency | Not approved; kept as an alternative, unused in the plan |
