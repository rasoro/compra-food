# Implementation Plan: Identity & Tenancy

**Branch**: `001-identity-tenancy` | **Date**: 2026-11-29 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-identity-tenancy/spec.md`

**Artifacts of this phase**: [research.md](./research.md) · [data-model.md](./data-model.md) ·
[contracts/identity-tenancy.openapi.yaml](./contracts/identity-tenancy.openapi.yaml) · [quickstart.md](./quickstart.md)

## Summary

Identity and multi-tenancy foundation of the SaaS: sign-up with email verification, authentication via
opaque server-side session, company creation, association of users with three fixed roles
(Owner, Administrator, Operator), invitations, user and company lifecycle, immutable history, and audit.

Technical approach (details and alternatives in `research.md`):

- **Backend** in Go 1.26 with the standard library, as a modular monolith with two modules (`identity`,
  `tenancy`), each with `domain`, `application`, `infrastructure`, and `transport` layers. Modules talk
  to each other only through `public` packages.
- **Three-layer isolation**: mandatory `Scope` type in the repositories (fails closed in code),
  SQLC queries always filtered by `company_id`, and RLS with `FORCE` in PostgreSQL using an
  application role without `BYPASSRLS`.
- **Passwords** with argon2id (`golang.org/x/crypto`, approved); single-use **tokens** and **sessions** stored
  only as SHA-256; **sessions** revocable on the server, no JWT (ADR-0001).
- **No Redis and no queues**: rate limiting in PostgreSQL, emails sent asynchronously with limited
  concurrency, periodic scheduled jobs protected by advisory lock.
- **Frontend** React + TypeScript + shadcn/ui + Tailwind, mobile-first, no authoritative business rules.

## Technical Context

**Language/Version**: Go 1.26 (backend); TypeScript 5 with React 19 and Node.js 24 (frontend)

**Primary Dependencies**:
- Backend, standard library for HTTP, JSON, cryptography, logging, and metrics.
- Backend, approved: `github.com/jackc/pgx/v5`, `golang.org/x/crypto` (argon2id), `sqlc` (generation) and
  `github.com/pressly/goose/v3`.
- Frontend, approved: Vite, React Router, Tailwind CSS, shadcn/ui and a typed client generated from
  OpenAPI. Details in `research.md`, section "Approvals summary".

**Storage**: PostgreSQL 16 (local environment uses 16.15). Versioned migrations with goose.

**Testing**: `go test` for unit tests (fakes of the ports) and integration with real PostgreSQL
(`-tags=integration`). Frontend with Vitest (approved). No `testcontainers`.

**Target Platform**: Linux in a container for the API; modern browsers on mobile and desktop for the interface.

**Project Type**: web-service (REST API) with an administration web application (SPA).

**Performance Goals**:
- Authenticated read (session, role, and state validation): up to 2 database queries per request.
- Login: p95 ≤ 800 ms (includes the argon2id hash; parameters calibrated in a performance test).
- Other read operations: p95 ≤ 150 ms on the data of one company.
- Definitive targets will be defined after the MVP (PRD §10.2).

**Constraints**:
- No Redis, queues, messaging, or ORM (Constitution XIV and V).
- Authorization only in the backend; the frontend does UX only.
- Rate limiting on all public endpoints (FR-068).
- No secret, token, or password in logs, audit events, or emails (FR-069, SC-011).
- Logs, metrics, and errors with `request_id` and, when applicable, `company_id`.

**Scale/Scope**: MVP with one owner user per company and few companies per user at the start. Model
prepared for thousands of companies and for 1 to N stores per company (FR-027). No plan limits in this feature.

## Constitution Check

*GATE: must pass before Phase 0 and be re-evaluated after the design (Phase 1).*

Source: `.specify/memory/constitution.md` v1.0.0 and `.cursor/rules/project.mdc`.

### Evaluation before Phase 0

| Principle | Status | Note |
|---|---|---|
| I. Modular Architecture | PASS | Two modules (`identity`, `tenancy`) with `public` packages. Dependencies declared in research R16. |
| II. Multi-tenancy and Isolation | PASS | Every scoped entity has `company_id`. Three-layer isolation (research R5). Two-company test mandatory. |
| III. Go Backend | PASS | Layers with dependencies pointing inward; domain imports neither HTTP nor database. |
| IV. Frontend | PASS | React, TypeScript, shadcn/ui, and Tailwind. Extra libraries approved by the reviewer. |
| V. Database | PASS | PostgreSQL, reversible migrations (goose), SQLC, and pgx. Approved. |
| VI. REST API | PASS | `/api/v1`, standardized error, OpenAPI in `contracts/`. |
| VII. Security and Privacy | PASS | Opaque session, argon2id, hashed tokens, rate limiting, validated origin, LGPD (data-model §6). |
| VIII. Financial Consistency | N/A | Feature without monetary values (BR-015). |
| IX. Explicit Lifecycle | PASS | State machines in data-model §2, invalid transitions rejected. |
| X. History and Traceability | PASS | Append-only history and audit, with a trigger without exceptions. Company deletion is logical and removes nothing. |
| XI. Testing and Acceptance Criteria | PASS | All ACs have a scenario; traceability matrix in the spec; tests listed in quickstart §6. |
| XII. External Integrations via Adapters | PASS | `mail.Mailer` as a port, SMTP adapter, fake in tests. |
| XIII. Observability | PASS | slog with correlation, `/healthz`, `/readyz`, essential metrics (research R18). |
| XIV. Operational Simplicity | PASS | No Redis, queues, or new services. In-process scheduled jobs with advisory lock. |
| XV. Controlled Evolution | PASS conditional | Significant architectural decisions (opaque session, isolation with RLS) require an ADR before implementation. |
| Product: scope | PASS | No driver, GPS, marketplace, back-office, or store. Table `stores` is a reference only (research R19). |
| Workflow: plan | PASS | Constitution Check, dependencies, and deviations documented. |

### Re-evaluation after the design (Phase 1)

| Check | Result |
|---|---|
| Each company-scoped table has `company_id NOT NULL`, FK, and RLS with `FORCE` | PASS (data-model §1, §5) |
| Each requirement has an AC and a planned test | PASS (spec, matrix; quickstart §6) |
| Contract operations: company permission in `x-permission`, or public with rate limit, or authenticated session only | PASS (contract, 33 operations). Every `security: []` has `x-rate-limit` or is health |
| States and transitions without gaps | PASS (data-model §2) |
| No personal data field without a declared purpose | PASS (spec, LGPD table) |
| No technology added without written justification | PASS (research). Dependencies approved by the reviewer |

### Gates

- **Unjustified violations**: none.
- **Justified deviations**: none related to the Constitution. The logical deletion of the company eliminated the previously recorded immutability deviation.
- **Preconditions before `/speckit-tasks` and implementation** (do not block this plan):
  1. ~~Approval of the dependencies~~ **Done**: all approved by the reviewer (see `research.md`).
  2. Acceptance of **ADR-0001** (opaque session on the server, instead of JWT) and **ADR-0002** (isolation with
     `Scope` and RLS). Written in `docs/adr/0001-opaque-session-on-server.md` and `docs/adr/0002-tenant-isolation-scope-rls.md`, with status *Proposed* until the reviewer accepts them.
  3. Define retention and physical deletion of the data of deleted companies in a future spec, with legal review (including on keeping name, email, IP, and agent after the logical deletion of an account), before specs 006 and 007.

## Project Structure

### Documentation (this feature)

```text
specs/001-identity-tenancy/
├── spec.md                       # Specification (approved for planning)
├── plan.md                       # This file
├── research.md                   # Phase 0: decisions and alternatives
├── data-model.md                 # Phase 1: tables, states, RLS, logical deletion
├── quickstart.md                 # Phase 1: validation script
├── contracts/
│   └── identity-tenancy.openapi.yaml   # Phase 1: REST contract /api/v1
├── checklists/
│   └── requirements.md           # Spec quality checklist
└── tasks.md                      # NOT created here (/speckit-tasks phase)
```

### Source Code (repository root)

Chosen layout: **Go backend + React frontend in sibling folders**, each with its own toolchain.

```text
backend/
├── go.mod
├── sqlc.yaml
├── api/
│   └── openapi.yaml                    # Published copy of the contract; changes in the same PR
├── db/
│   ├── migrations/                     # goose: 0001..0005, each with Up and Down
│   └── queries/
│       ├── identity/*.sql              # SQLC per module
│       └── tenancy/*.sql
├── cmd/
│   └── api/main.go                     # Composition: config, pool, routes, jobs, metrics
├── internal/
│   ├── platform/
│   │   ├── config/                     # Environment variables, validation at startup
│   │   ├── httpx/                      # request-id, logs, recovery, origin (R4), standard error
│   │   ├── db/                         # Pool, scoped transaction (app.company_id, app.user_id), role guard
│   │   ├── clock/                      # Injectable clock (deterministic tests)
│   │   ├── ratelimit/                  # Counters in PostgreSQL (R13)
│   │   ├── jobs/                       # Scheduler with advisory lock (R12)
│   │   ├── mail/                       # Mailer port, async dispatcher, SMTP, fake
│   │   ├── metrics/                    # Counters and /metrics (R18)
│   │   └── errs/                       # Error code catalog and standardized error
│   ├── identity/
│   │   ├── domain/                     # User, password (policy, argon2id), token, session, email
│   │   ├── application/                # Sign-up, verification, login, sessions, password, account, deletion
│   │   ├── infrastructure/postgres/    # Repositories and generated SQLC code
│   │   ├── transport/http/             # API handlers and DTOs
│   │   └── public/                     # Authenticator, UserDirectory, ReleaseMemberships
│   └── tenancy/
│       ├── domain/                     # Company, Membership, Invitation, Role, Permission, Scope, lifecycle
│       ├── application/                # Companies, selection, members, invitations, audit, scheduled jobs, logical deletion
│       ├── infrastructure/postgres/    # Repositories and generated SQLC code
│       ├── transport/http/             # API handlers and DTOs
│       └── public/                     # Scope, Authorizer, StoreOwnership, ActiveCompany
└── tests/
    └── integration/                    # Real PostgreSQL: isolation, RLS, concurrency, idempotency

frontend/
├── src/
│   ├── components/ui/                  # shadcn/ui (composed components, no ad hoc fork)
│   ├── features/
│   │   ├── auth/                       # Sign-up, verification, login, reset
│   │   ├── account/                    # Account, password, email, deletion
│   │   ├── companies/                  # Creation, selection, active company, lifecycle
│   │   ├── members/                    # Members and roles
│   │   ├── invitations/                # Invitations and acceptance
│   │   └── audit/                      # Audit query
│   ├── lib/api/                        # Typed fetch client; errors mapped by code/details
│   └── routes/                         # Routes and route protection (UX; authorization is the backend's)
└── tests/                              # Component and accessibility tests (Vitest)
```

**Structure Decision**: modular monolith in Go (`backend/`) with two domain modules and a frontend
SPA (`frontend/`), per Constitution I, III, and IV and PRD §11. A single API binary; periodic scheduled jobs
run in the same process with a database lock. There is no separate email, jobs, or identity service.

## Implementation plan by phase (order for `/speckit-tasks`)

1. **Foundation**: `platform` (config, pool, scoped transaction, role guard, standard error, logs,
   request-id, origin, health, metrics, clock) and migrations 0001 to 0005 with a reversibility test.
2. **Identity**: password (policy, argon2id, password list), sign-up, verification, login, session,
   logout, reset, password and email change, account deletion (US1, US6, US7-deletion).
3. **Companies and isolation**: idempotent creation, active company selection, `Scope`, RLS, two-company
   test and schema guard (US2, US3).
4. **Roles and members**: permission matrix, invitations, acceptance, role change, removal and leaving,
   protection of the last Owner (US4, US5).
5. **Lifecycle and history**: deactivation, reactivation, logical deletion by scheduled job, state history, audit
   and paginated query (US7, US8).
6. **Hardening**: complete rate limiting, metrics, log review for secrets, concurrency tests,
   complete quickstart and frontend accessibility review (FR-071).

Each step only closes with the tests of its quickstart section and with the traceability updated in the spec.

## Complexity Tracking

> Fill in only with justified violations of the Constitution Check.

| Deviation | Why it is needed | Simpler alternative rejected because |
|---|---|---|
| _No immutability deviation_: company deletion is logical (soft delete) and history and audit are not altered | — | — |
| **Double isolation layer (application + RLS)** | Constitution II requires that leakage between companies be impossible, not merely improbable | Application-only filtering leaves a forgotten `WHERE` as a silent failure; RLS with `FORCE` fails closed in the database |
| **Asynchronous email without outbox** | Avoids a timing difference between "exists" and "does not exist" (SC-005) without persisting tokens in plain text | Outbox would require encrypting token payloads or storing tokens in plain text (forbidden by FR-069). Accepted trade-off: email loss if the process crashes, mitigated by resending (FR-070) |
| **Metrics without a library** (stdlib counters) | Avoids a new dependency without proven need (Constitution XIV) | `prometheus/client_golang` is an approvable alternative; the switch stays confined to the `metrics` package |
| **Table `stores` before spec 002** | AC-3.5 and FR-050 require real validation of a store belonging to the company, with integrity via FK | A test table outside the schema would not test the real constraint |
| **FKs between modules** (`memberships.user_id → users`, `sessions.active_company_id → companies`) | Referential integrity required by Constitution V | Without FK, consistency would depend on code. Modules do not read each other's internal tables; they communicate only through `public` |

## Decisions to record in ADR (Constitution XV)

- **ADR-0001 — Opaque server-side session instead of JWT**: immediate revocation and per-request revalidation
  (FR-015, SC-003, SC-004). Context, decision, alternatives (JWT with a blocklist), and consequences.
- **ADR-0002 — Tenant isolation with a typed `Scope` and RLS with `FORCE`**: defense layers, application role
  without `BYPASSRLS`, startup guard, and mandatory test rules.

Both must be created in `docs/adr/` with sequential numbering before the implementation phase.

## Risks and points of attention for the review

| Risk | Impact | Mitigation |
|---|---|---|
| argon2id calibration may exceed the login p95 on modest hardware | Slow login | Parameters in the hash itself; calibrate in the target environment before release |
| Data of deleted companies and IP in the audit are retained with no defined period | Conflict with the LGPD right of erasure, and data growth | Future spec defines the period and physical deletion, with legal review before specs 006 and 007. Until then, nothing is deleted |
| More than one API instance without coordination | Duplicated scheduled jobs or inconsistent counters | Advisory lock for scheduled jobs; counters in the database |
| Origin IP behind a proxy | Improper or ineffective rate limit | Explicit `TRUSTED_PROXIES`; default ignores headers |
| Go module path: `compra-food/backend`, confirmed by the reviewer and aligned with the repository name | None relevant; the module path only changes if the repository is moved to another host | Use `compra-food/backend` in `go.mod` and in imports |
| Rate limits and validity periods are initial values | May produce false positives | Configurable; adjustable in the plan without changing requirements (spec, Assumptions) |

## Done When

- [x] Phase 0 completed: `research.md` with no open `NEEDS CLARIFICATION`.
- [x] Phase 1 completed: `data-model.md`, `contracts/`, `quickstart.md`.
- [x] Constitution Check evaluated before and after the design; deviations in Complexity Tracking.
- [x] Implementation preconditions listed (approvals, ADRs, legal review).
- [x] Plan approval by the reviewer (2026-12-02), including logical deletion of company and account (reusable email, revoked credential) and retention with no defined period, with legal review pending in a future spec.
