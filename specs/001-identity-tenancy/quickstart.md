# Quickstart: validation of feature 001 (Identity & Tenancy)

**Contract**: [contracts/identity-tenancy.openapi.yaml](./contracts/identity-tenancy.openapi.yaml)
**Model**: [data-model.md](./data-model.md) | **Decisions**: [research.md](./research.md)

This guide proves that the feature works end to end. It contains no implementation. The commands
assume the approved tools (see "Approvals summary" in `research.md`).

---

## 1. Prerequisites

- Go 1.26, Docker (with Compose), PostgreSQL client (`psql`), `curl`, `jq`.
- Node.js 24 (for the frontend, when it exists).
- Approved dependencies: pgx/v5, golang.org/x/crypto, sqlc, goose, Mailpit and the frontend stack.

## 2. Start the local environment

1. Start PostgreSQL 16 and the email catcher (Mailpit) with Docker Compose at the repository root.
2. Create two roles in the database:
   - **Schema owner** (migrations): `compra_owner`, with `LOGIN`.
   - **Application**: `compra_app`, with `LOGIN NOSUPERUSER NOBYPASSRLS`. It receives only `SELECT, INSERT,
     UPDATE, DELETE` on the tables. It never owns the tables.
3. Set environment variables (example values; real secrets come from the environment, never from the repo):

| Variable | Example | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgres://compra_app:…@localhost:5432/compra` | Application connection |
| `MIGRATIONS_URL` | `postgres://compra_owner:…@localhost:5432/compra` | Migrations connection |
| `APP_ORIGIN` | `http://localhost:5173` | Allowed origin (R4) |
| `TRUSTED_PROXIES` | (empty) | Trusted proxies for the origin IP (R13) |
| `SMTP_ADDR` | `localhost:1025` | Local email capture |
| `SMTP_FROM` | `no-reply@compra-food.local` | Sender |

## 3. Migrate the database

```bash
goose -dir backend/db/migrations postgres "$MIGRATIONS_URL" up
goose -dir backend/db/migrations postgres "$MIGRATIONS_URL" down-to 0   # reversibility (V)
goose -dir backend/db/migrations postgres "$MIGRATIONS_URL" up
```

**Expected**: the five migrations go up, down and up again without error (Constitution V).

## 4. Start the API

```bash
cd backend && go run ./cmd/api
curl -s localhost:8080/healthz      # 200
curl -s localhost:8080/readyz       # 200 (also confirms that DATABASE_URL does not have BYPASSRLS)
```

**Expected**: if `compra_app` has `SUPERUSER` or `BYPASSRLS`, the process refuses to start (R5).

## 5. Manual validation script

Use `B=http://localhost:8080/api/v1` and one cookie jar per user (`-c`/`-b`). All calls that change
state send `-H "Origin: http://localhost:5173"`.

### 5.1 Sign-up and verification (US1)

1. Sign up Ana and Bruno with distinct emails:
   `POST $B/auth/signup` → **202** with a body identical to that of an already registered email.
2. Repeat Ana's sign-up with the email in uppercase and with spaces → **202**, same body; no new
   user (AC-1.2).
3. Open Mailpit (`localhost:8025`) and copy Ana's verification token.
4. Confirm: `POST $B/auth/email-verification/confirm` `{ "token": "…" }` → **200**, state `active`.
5. Reuse the same token → **400** `TOKEN_INVALID_OR_EXPIRED` (AC-1.4).
6. Login: `POST $B/auth/sessions` → **200**, cookie `__Host-session` with `HttpOnly; Secure`.
7. Login with a wrong password and with a nonexistent email → **401** `AUTH_INVALID_CREDENTIALS`, **identical
   bodies** (AC-1.7).
8. After 5 failures from the same origin → **429** `AUTH_RATE_LIMITED` even with the correct password, until the
   block expires (AC-1.8).
9. `DELETE $B/auth/sessions` → **204**; the next call with the same cookie → **401**
   `AUTH_SESSION_REQUIRED` (AC-1.9).

### 5.2 Company creation and idempotency (US2)

1. Ana creates a company: `POST $B/companies` with `Idempotency-Key: k-1` → **201**, role `owner`.
2. Repeat with the same key and the same body → **201** with the same company (AC-2.3).
3. Repeat the key with a different body → **409** `IDEMPOTENCY_KEY_REUSED`.
4. Without `Idempotency-Key` → **422** `VALIDATION_FAILED` (field `Idempotency-Key`).
5. Bruno (pending, unverified) tries to create a company → **403** `AUTH_EMAIL_NOT_VERIFIED` (AC-1.5).

### 5.3 Isolation between two companies (US3, the mandatory test)

1. Ana creates the company **Alfa**; Bruno (verified) creates the company **Beta**.
2. Ana selects Alfa (`PUT $B/session/active-company`). Bruno selects Beta.
3. Bruno tries to read, change and list members using IDs from **Alfa** (obtained from Ana):
   `GET/PATCH/DELETE $B/company/members/{alfa-id}` → **404** `RESOURCE_NOT_FOUND`, with no Alfa data
   in the body (AC-3.1, FR-047).
4. Bruno sends Alfa's `company_id` in the body of `PUT /session/active-company` → **404**
   `RESOURCE_NOT_FOUND` (no active membership; AC-3.4).
5. Without an active company, `GET $B/company` → **409** `AUTH_COMPANY_NOT_SELECTED` (AC-3.3).

### 5.4 Roles and invitations (US4, US5)

1. Ana (owner of Alfa) invites Carla as `operator`: `POST $B/company/invitations` → **201**.
2. Carla creates an account through the invitation link: `POST $B/invitations/signup` → **201**, account already active (AC-5.4).
3. Ana invites Diego as `admin` → **201**. Diego (admin) tries to invite an `owner` → **403**
   `PERMISSION_DENIED` (AC-4.2).
4. Diego (admin) tries to remove Ana (owner) → **403** `PERMISSION_DENIED` (AC-4.3).
5. Carla (operator) tries to list invitations → **403** (AC-4.1).
6. Carla accepts an invitation meant for someone else → **403** `EMAIL_MISMATCH` (AC-5.5).
7. Ana tries to demote herself → **403** (AC-4.4). With Diego as a second owner, she promotes Diego to
   owner with the correct `password` (AC-4.4); without `password` → **401**.
8. Ana tries to leave Alfa without another owner → **409** `LAST_OWNER_REQUIRED` (AC-5.12).
9. Ana removes Carla (`DELETE $B/company/members/{id}`) → **204**. Carla's next call on Alfa →
   **409** `AUTH_COMPANY_NOT_SELECTED`, without logging in again (AC-3.7, FR-015).

### 5.5 Deactivation and reactivation (US7)

1. Owner deactivates Alfa with password → **200**; pending invitations become `revoked` (AC-7.1).
2. Diego (admin) tries to read Alfa → **409** `COMPANY_NOT_ACTIVE`.
3. Owner reactivates within the 30 days → **200** (AC-7.2).
4. Force the end of the deadline (adjust `reactivation_deadline` in the test database) and run the logical
   deletion job → Alfa becomes `deleted` with `deleted_at` set and **name preserved**; memberships
   ended; `deactivated → deleted` state in `state_history` and `company.deleted` event (AC-7.3,
   data-model §6). Check in the database that no row of `companies`, `stores`, `invitations`,
   `state_history` or `audit_events` for Alfa was removed.
5. Try to select or reactivate the deleted Alfa → **404** `RESOURCE_NOT_FOUND`, since there is no longer an active
   membership (AC-7.2, FR-057).

### 5.6 Account deletion (US7)

1. Bruno (sole owner of Beta) tries to delete the account → **409** `SOLE_OWNER_BLOCKS_DELETION` (AC-7.5).
2. Bruno invites Ana to Beta as `owner`; Ana accepts (AC-5.3). Now Bruno is no longer the sole
   Owner and deletes the account with password → **204** (AC-7.4).
3. Bruno's email becomes free: a new sign-up with the same email → **202** and a new user (FR-055).
4. Bruno's old audit events keep an opaque `actor_user_id`, and no API response exposes his name
   or email; the events **retain** IP and user-agent (FR-063, FR-065, AC-8.5).
5. Login with Bruno's old email and password → **401** `AUTH_INVALID_CREDENTIALS`, identical to that of a nonexistent
   email (AC-1.7). In the test database, the old row has `state = 'deleted'`, `deleted_at` set,
   `password_hash` null and `email` and `display_name` preserved; no row was removed.

### 5.7 Audit and history (US8)

1. Owner lists `GET $B/company/audit-events` → sees Alfa's events only (AC-8.3).
2. Diego (admin) lists → also sees them; Carla (operator) → **403**.
3. No event contains a password, token or cookie (SC-011). Verify with `grep` in the log records and
   in the `details` of the rows (`audit_events`).
4. Try a direct `UPDATE` or `DELETE` on `state_history` as `compra_app` → trigger error (AC-8.4).

## 6. Automated tests

```bash
cd backend
go test ./...                                              # unit (domain and application, fakes)
TEST_DATABASE_URL="$MIGRATIONS_URL" go test -tags=integration ./...   # real PostgreSQL
```

Mandatory integration tests (see `research.md` R14):
- Isolation of two companies on every resource, including lists and searches (`SC-002`).
- Schema guard: every table with `company_id` has `relrowsecurity` and `relforcerowsecurity`.
- Last Owner concurrency with two simultaneous transactions (`SC-007`).
- Idempotency with parallel requests (`AC-2.3`).
- Every state transition of data-model §2 (valid and invalid).
- OpenAPI contract: registered routes × operations in the contract file (no route without a declaration).

## 7. Completion criteria

- All steps of section 5 produce the expected result.
- `go test ./...` and the integration suite pass, with coverage of every `AC-*` and `FR-*` in the
  spec's traceability matrix (SC-010).
- `GET /metrics` exposes the essential metrics (R18), and the logs contain `request_id` and, when applicable,
  `company_id`.
