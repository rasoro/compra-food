# Compra Food Constitution

Multi-tenant SaaS platform for food-service businesses: online store, catalog, orders, payments, and
delivery tracking. This document defines mandatory and verifiable principles. The words MUST/MUST NOT
indicate a non-negotiable rule; SHOULD indicates a default rule that may be exceeded with a written
justification (ADR or the "Complexity Tracking" section of the plan).

## Core Principles

### I. Modular Architecture
The system MUST be a modular monolith, with separate business domains (e.g., catalog, orders,
payments, deliveries, stores/tenants) and explicit responsibilities. Modules MUST communicate through
the public interfaces of other modules, never by accessing another domain's internal tables or types.
Microservices MUST NOT be introduced without an ADR providing architectural justification.
*Rationale*: keeps a small team productive and allows future extraction only when proven necessary.

### II. Multi-tenancy and Isolation
Every business entity MUST belong to a company (`company_id`) and, when applicable, to a store
(`store_id`). Every query and mutation MUST be filtered by tenant. Every operation MUST validate
authorization on the backend, never trusting tenant data sent by the client. The model MUST support
multiple stores per company, although the MVP provides only one. Cross-company access MUST be
impossible and covered by automated tests.
*Rationale*: cross-tenant data leakage is the most serious risk in a SaaS.

### III. Go Backend
The backend MUST be written in Go and separated into layers: domain, application, infrastructure, and
HTTP transport. Business rules (domain and application) MUST NOT import HTTP frameworks, database
drivers, or presentation-layer types; dependencies MUST point inward via interfaces.
*Rationale*: rules are testable in isolation and independent of frameworks.

### IV. Frontend
The frontend MUST use React, TypeScript, shadcn/ui, and Tailwind CSS. Components MUST be reusable and
accessible (semantic HTML, keyboard focus, contrast, labels). The public store MUST be designed
mobile-first. The frontend MUST NOT contain authoritative business rules (price, total, status).
*Rationale*: end customers predominantly access the store from mobile devices.

### V. Database
PostgreSQL MUST be the transactional database. All schemas MUST evolve through versioned migrations,
with constraints (NOT NULL, UNIQUE, CHECK), indexes suited to the queries, and referential integrity
enforced through foreign keys. Data access MUST prefer explicit SQL with SQLC (generated typed code).
ORMs MUST NOT be introduced without an ADR.
*Rationale*: integrity enforced by the database, auditable and typed queries.

### VI. REST API
The API MUST be REST with explicit versioning (e.g., `/api/v1`). Contracts MUST be consistent
(naming, pagination, date formats), with input validation, a standardized error format (stable code,
message, per-field details), and up-to-date documentation (OpenAPI). Breaking changes MUST require a
new version.
*Rationale*: predictability for the frontend and future integrations.

### VII. Security and Privacy
Authentication and authorization MUST be enforced on the backend for every non-public endpoint. Inputs
MUST be validated and sanitized. Public endpoints (store, checkout, tracking) MUST have rate limiting.
Public order tracking MUST use a secure, random, unguessable token (never sequential IDs). Personal
data MUST be handled in compliance with LGPD (Brazil's data protection law): data minimization, declared
purpose, restricted access, and the ability to fulfill data subject requests. Secrets MUST be kept out
of the repository.
*Rationale*: the platform processes personal and financial data of third parties.

### VIII. Financial Consistency (NON-NEGOTIABLE)
Monetary values MUST be stored and transmitted as integers in the smallest currency unit (cents), with
an explicit currency when necessary; `float` MUST NOT be used for money. Prices, discounts, fees, and
totals MUST be recalculated on the backend from the catalog; values sent by the frontend MUST be
ignored for financial purposes. Financial operations and webhooks MUST be idempotent (a persisted
idempotency key and safe processing against repetition and concurrency). A payment confirmation made
by the browser MUST NOT be treated as financial confirmation; only the gateway's confirmation (a verified
webhook or a server-to-server query) may change the payment state.
*Rationale*: prevents fraud, value divergence, and duplicate charges.

### IX. Explicit Lifecycle
Order, payment, and delivery MUST each have independent state machines. Each state machine MUST document
its states and allowed transitions; transitions MUST be explicit, validated in the domain, and auditable.
Invalid transitions MUST be rejected with a standardized error. The delivery status MUST be updated
manually through the administrative panel, since delivery is executed externally.
*Rationale*: prevents inconsistent states and improper coupling between payment and delivery.

### X. History and Traceability
Orders MUST store snapshots of the relevant commercial data at the time of purchase (name, price,
options, add-ons, fees, address, and the customer data required). Changing products or prices MUST
NOT alter existing orders. Every state change (order, payment, delivery) MUST produce an immutable
history record with date/time (UTC), previous state, new state, and the responsible actor (user,
system, or webhook) when applicable.
*Rationale*: support, auditing, and financial disputes.

### XI. Testing and Acceptance Criteria
Business rules MUST have unit tests. Persistence, authorization, multi-tenancy, checkout, and payments
MUST have integration tests (against a real PostgreSQL). Every specification requirement MUST have
verifiable acceptance criteria, and every criterion MUST be traceable to at least one test or a
documented manual verification. A bug fix MUST include a regression test.
*Rationale*: confidence to evolve the system without breaking isolation or the financial flow.

### XII. External Integrations via Adapters
Payment gateways, storage, notifications, and other providers MUST be accessed through interfaces
defined in the application/domain layer and implemented by adapters in the infrastructure layer.
Business rules MUST NOT reference provider SDKs or types. Adapters MUST be replaceable by fakes in
tests. Webhooks MUST have verified signatures.
*Rationale*: avoids vendor lock-in and allows testing without real providers.

### XIII. Observability
The system MUST emit structured logs (with request correlation and, when applicable, tenant
correlation), expose health checks (liveness and readiness), and expose essential metrics (latency,
error rate, orders, payment/webhook failures). Logs MUST NOT contain passwords, tokens, secrets,
sensitive financial data (e.g., card data), or unnecessary personal data.
*Rationale*: diagnosable operations without compromising privacy.

### XIV. Operational Simplicity
Solutions MUST be the simplest that fit the product's current stage. Redis, queues/messaging,
microservices, and distributed infrastructure MUST NOT be added without proven need (measurement or
requirement) recorded in an ADR. Deployment and operation MUST be feasible for a small team.
*Rationale*: low operational cost and a smaller surface for failures.

### XV. Controlled Evolution
Significant architectural changes MUST be documented in ADRs (context, decision, alternatives,
consequences). Scope changes MUST be reflected in the specification (spec/plan/tasks) before
implementation. Out-of-scope features MUST NOT be implemented without explicit approval.
*Rationale*: keeps specification and code aligned.

## Product Constraints and Scope

Current scope: an online store per company (one store in the MVP, model prepared for several), public
store reachable through an exclusive URL (slug), categories, products, option groups and add-ons,
checkout without mandatory customer registration, online and on-delivery payment, order and status
management, manual delivery status updates through the panel, and public order tracking via a secure
token.

Mandatory constraints (MUST NOT):
- Implement registration, management, or assignment of delivery drivers, nor a driver app.
- Implement GPS tracking.
- Implement a marketplace with multiple establishments in a single public store.
- Allow cross-company access.
- Treat a payment confirmation made by the browser as financial confirmation.
- Alter existing orders as a result of product or price changes.
- Introduce out-of-scope features without approval.

Modeling requirements:
- The store slug MUST be globally unique, validated, and protected against reserved words.
- Checkout MUST work without a customer account; customer data MUST be limited to what is necessary.
- Delivery is executed externally; the system only records its status and history.

## Development Workflow and Quality Gates

- All work MUST follow the Spec Kit flow: specify → plan → tasks → implement, with the plan's
  "Constitution Check" section validating each principle before design and after design.
- Every specification MUST declare: affected tenants/stores, states and transitions involved, financial
  impact, personal data handled, endpoints (with version), and verifiable acceptance criteria.
- Every PR MUST: pass lint, build, and tests; include versioned and reversible migrations when the schema
  changes; include tenant isolation tests for new endpoints/queries; update the API documentation;
  and reference the spec and the acceptance criteria it satisfies.
- Every PR MUST be reviewed for compliance with this Constitution.
- Deviations MUST be recorded with justification in the plan's "Complexity Tracking" section and, if
  architectural, in an ADR.
- ADRs MUST be stored in `docs/adr/` and numbered sequentially.

## Governance

This Constitution takes precedence over any other practices, conventions, and preferences of the project.

**Amendments**: proposed through a PR that changes this file, with justification, the impact on existing
specs/plans/tasks, and a migration plan when there is a breaking change. Requires approval from the
project's technical lead. The Sync Impact Report MUST accompany the amendment during review.

**Versioning (SemVer)**:
- MAJOR: removal or incompatible redefinition of principles or governance.
- MINOR: new principle/section or material expansion of guidance.
- PATCH: clarifications, wording, and fixes without semantic change.

**Compliance**: every plan MUST include a Constitution Check; every PR MUST be reviewed for compliance;
violations MUST be corrected or justified and approved before merge. Compliance SHOULD be reassessed at
the end of each milestone/release.

**Development guidance**: use the artifacts in `specs/` (spec, plan, tasks) and the ADRs in `docs/adr/`
as the runtime development guide.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
