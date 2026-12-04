# Feature Specification: Identity & Tenancy

**Feature Branch**: `001-identity-tenancy`

**Created**: 2026-11-29

**Status**: Draft (awaiting review — do not advance to plan/tasks/implement)

**Input**: User description: "001 — Identity & Tenancy: identity, authentication and multi-tenancy system that will serve as the foundation for the other SaaS modules (users, authentication, companies, association of users with companies, roles and permissions, data isolation, preparation for multiple stores per company, lifecycle of users and companies)."

**Mandatory sources consulted**: `.specify/memory/constitution.md` (v1.0.0), `.cursor/rules/project.mdc`, `docs/PRD.md` (v1.0).

**PRD traceability**: RF-001 to RF-008, RN-001, RN-002, RN-004, RN-030, RN-034, RN-035, sections 5 (multi-tenancy) and 10.1/10.6 (security/LGPD).

---

## Overview and glossary

| Term | Definition in this specification |
|---|---|
| **User** | Person with credentials to access the platform (owner, administrator or operator of one or more companies). It is a **global** identity and does not belong to any company by itself. |
| **Company (tenant)** | Organization responsible for a commercial operation. It is the data isolation boundary. |
| **Store** | Commercial establishment belonging to a company. **Its management is outside this specification** (spec 002); here we only ensure that the tenancy model supports 1..N stores per company. |
| **Membership** | Link between a user and a company, with exactly one role. It is the element that grants access to a company's data. |
| **Role** | Owner, Administrator or Operator (PRD §5.3). |
| **Invitation** | Offer, sent by email, for a specific email address to join a company with a defined role. |
| **Active company (of the session)** | The company in whose context the current session operates. It is defined on the server, validated against the user's memberships. |
| **End customer** | Whoever buys at the public store. **Is not a user** of this platform (checkout without an account, Constitution — Product Constraints). |

**Stores in this spec**: no store operation is created or exposed. Creating the company does **not** create a store. The rule "one active store per company in the MVP" (RN-003) belongs to spec 002.

---

## User Scenarios & Testing *(mandatory)*

> Each story is independently testable. Scenario IDs (`AC-<story>.<n>`) are referenced in the traceability matrix (section "Traceability Matrix").

### User Story 1 - Sign-up, email verification and session (Priority: P1)

A person creates their account with email and password, confirms the email, and signs in to and out of the platform securely.

**Why this priority**: without authenticated identity no other module can exist; it is the entry point of the entire product (PRD §8.1, steps 1–2).

**Independent Test**: sign up a user, verify the email, authenticate, fetch their own account and end the session; try to reuse the ended session.

**Acceptance Scenarios**:

1. **AC-1.1** — **Given** an email not yet registered, **When** the person submits email, a valid password and name, **Then** a user is created in the *Pending verification* state, a verification email is sent and the response is the neutral sign-up response.
2. **AC-1.2** — **Given** an email already registered (in any combination of uppercase/lowercase and leading/trailing spaces), **When** someone tries to sign it up, **Then** the response is **identical** to the success one (same status, body and observable behavior), no second user is created and the email owner receives a notice.
3. **AC-1.3** — **Given** a password with fewer than 10 characters, present in the common passwords list or equal to the email, **When** the person tries to sign up (or, later, change/reset the password), **Then** the operation fails with `VALIDATION_FAILED` with detail on the `password` field and nothing is persisted.
4. **AC-1.4** — **Given** a valid verification link, **When** it is opened, **Then** the user becomes *Active* and the token is consumed; **And** reopening the same link, or opening a link older than 24 h, returns `TOKEN_INVALID_OR_EXPIRED`.
5. **AC-1.5** — **Given** a user *Pending verification*, **When** they authenticate, **Then** they can see their own account and request a new verification email, but **cannot** create a company or accept an invitation (`AUTH_EMAIL_NOT_VERIFIED`).
6. **AC-1.6** — **Given** correct credentials, **When** the user authenticates, **Then** a session is created and no response contains the password or anything derived from the password.
7. **AC-1.7** — **Given** a nonexistent email **and** a wrong password for an existing email, **When** each tries to authenticate, **Then** both responses are identical (`AUTH_INVALID_CREDENTIALS`, same status and body).
8. **AC-1.8** — **Given** 5 consecutive authentication failures for the same account from the same origin, **When** a new attempt occurs (even with the correct password) during the lockout period, **Then** the response is `AUTH_RATE_LIMITED`; **And** the lockout expires on its own; **And** the account owner, from another origin, is not permanently prevented from signing in.
9. **AC-1.9** — **Given** an active session, **When** the user ends the session, **Then** the next request with that session is rejected (`AUTH_SESSION_REQUIRED`).
10. **AC-1.10** — **Given** a session unused beyond the inactivity limit, or that reached the absolute duration limit, **When** it is used, **Then** it is rejected (`AUTH_SESSION_REQUIRED`).
11. **AC-1.11** — **Given** a user with several active sessions, **When** they request to end all sessions, **Then** all of them (including the current one) are rejected from the next request onward.
12. **AC-1.12** — **Given** an authenticated user, **When** they change the display name to a valid value, **Then** the new name is persisted and reflected when fetching the account.

---

### User Story 2 - Company creation (Priority: P1)

A verified user creates a company and becomes its Owner.

**Why this priority**: without a company there is no tenant; all following specs depend on the company context (PRD §8.1, step 3; RF-005).

**Independent Test**: with a verified user, create the company, confirm the Owner role and the active company in the session; repeat the request with the same idempotency key.

**Acceptance Scenarios**:

1. **AC-2.1** — **Given** an *Active* user (verified email), **When** they create a company with a valid name, **Then** the company is created in the *Active* state, the user receives an active membership with the *Owner* role, and the company becomes the active company of the session.
2. **AC-2.2** — **Given** a failure when creating the Owner's membership during creation, **When** the operation is interrupted, **Then** no company is persisted (all or nothing).
3. **AC-2.3** — **Given** the same creation request resent with the same idempotency key, **When** processed two or more times (including in parallel), **Then** there is a **single** company and the responses are equivalent.
4. **AC-2.4** — **Given** a name that is empty, only spaces, or longer than 120 characters, **When** creation is requested, **Then** it fails with `VALIDATION_FAILED` (field `name`).
5. **AC-2.5** — **Given** a user who is already Owner of company A, **When** they create company B, **Then** both exist independently and they have an *Owner* membership in each.
6. **AC-2.6** — **Given** a newly created company, **When** the available data and operations are inspected, **Then** no store exists and no store management operation is exposed by this feature.
7. **AC-2.7** — **Given** two companies created in sequence, **When** their public identifiers are compared, **Then** they are neither sequential nor predictable.
8. **AC-2.8** — **Given** a company, **When** an Owner/Administrator changes the name, **Then** the change is persisted and audited; **And** an Operator who attempts the same receives `PERMISSION_DENIED`.

---

### User Story 3 - Isolation between companies and active company (Priority: P1)

One company's data is never visible or changeable by users of another; users with several companies choose which one to operate in.

**Why this priority**: leakage between companies is the most serious risk of the SaaS (Constitution II; RF-008; RN-002; RN-030).

**Independent Test**: with two companies and distinct users, perform cross-company read, update, delete and list on all resources of this feature; switch the active company with a multi-company user.

**Acceptance Scenarios**:

1. **AC-3.1** — **Given** companies A and B with their own resources, **When** a user of A only tries to read, change, delete or list resources of B (supplying their identifiers), **Then** they receive `RESOURCE_NOT_FOUND` (or an empty list), indistinguishable from a nonexistent resource, without any data from B.
2. **AC-3.2** — **Given** a request carrying a company or store identifier of another company (path, query, body or header), **When** processed, **Then** that value never widens access: the operation takes place only in the context of the session's active company, or is rejected.
3. **AC-3.3** — **Given** a user with more than one company and no active company in the session, **When** they call a company-scoped operation, **Then** they receive `AUTH_COMPANY_NOT_SELECTED`.
4. **AC-3.4** — **Given** a user with memberships in A and B, **When** they select B as the active company, **Then** all subsequent operations act only on B; **And** selecting a company without an active membership returns `RESOURCE_NOT_FOUND`.
5. **AC-3.5** — **Given** the tenancy component exercised with synthetic data from two companies and two stores, **When** an entity tries to reference an entity of another company, or a store context that does not belong to the active company, **Then** the operation is rejected.
6. **AC-3.6** — **Given** an attempt to access company-scoped data **without** a company context (including from an internal process, scheduled task, email job, cache or export), **When** executed, **Then** it fails closed: error or empty result, **never** unfiltered data.
7. **AC-3.7** — **Given** a user with an active session in company X, **When** their membership is removed or their role is changed, **Then** the **next** request already reflects the change (access denied, role updated and, if removed, the session's active company discarded).
8. **AC-3.8** — **Given** request tracing, **When** a company-scoped operation is executed, **Then** logs and metrics include the request and company correlation, without secrets.
9. **AC-3.9** — **Given** a newly authenticated user, **When** they have 0, 1 or N active memberships, **Then**, respectively: they are directed to create a company/accept an invitation; the only company is selected automatically; they must explicitly choose the active company.

---

### User Story 4 - Roles and permissions (Priority: P1)

Each user can only do what their role, in the company in question, allows.

**Why this priority**: without role-based authorization there is no secure company administration (RF-007; PRD §5.3).

**Independent Test**: for each operation in the permissions matrix, execute with each role and verify allowed/denied; call the API directly without going through the interface.

**Acceptance Scenarios**:

1. **AC-4.1** — **Given** an Operator, **When** they try to invite, remove a member, change a role, edit the company, deactivate the company or view the audit, **Then** each attempt returns `PERMISSION_DENIED` — including direct API calls, without going through the interface.
2. **AC-4.2** — **Given** an Administrator, **When** they invite an Operator, **Then** it is allowed; **When** they invite an Administrator or Owner, **Then** `PERMISSION_DENIED`.
3. **AC-4.3** — **Given** an Administrator, **When** they try to remove or change the role of an Administrator or Owner, **Then** `PERMISSION_DENIED`.
4. **AC-4.4** — **Given** an Owner, **When** they change another member's role, **Then** it is allowed (with password confirmation when promoting someone to Owner); **When** they try to change their **own** role, **Then** `PERMISSION_DENIED`.
5. **AC-4.5** — **Given** a user who is Owner in company A and Operator in company B, **When** they attempt, in the context of B, an Owner-only operation, **Then** `PERMISSION_DENIED` (the role does not "leak" between companies).
6. **AC-4.6** — **Given** the set of this feature's API operations, **When** automatically verified, **Then** every non-public operation explicitly declares the required permission; an operation without a declared permission is denied by default and fails the verification.
7. **AC-4.7** — **Given** a user's role changed from Administrator to Operator, **When** they make the next request, **Then** they are already evaluated as an Operator.

---

### User Story 5 - Invitations and member management (Priority: P2)

Owners and Administrators bring people into the company and manage who has access.

**Why this priority**: the company only operates with a team (Operators) when other users are associated (RF-006), but it works with a single Owner, hence P2.

**Independent Test**: invite, accept (existing and new user), list, change role, remove and leave; try to remove the last Owner.

**Acceptance Scenarios**:

1. **AC-5.1** — **Given** an Owner (or Administrator, for Operator), **When** they invite an email with a role, **Then** a *Pending* invitation is created, an email is sent, and the invitation expires in 7 days.
2. **AC-5.2** — **Given** a pending invitation for email E in company C, **When** a new invitation for E in C is issued, **Then** the previous one is revoked and its token stops working.
3. **AC-5.3** — **Given** an authenticated *Active* user whose verified email is the invitation's, **When** they accept the invitation, **Then** the membership is created with the invitation's role, the invitation becomes *Accepted* and the token is consumed.
4. **AC-5.4** — **Given** a person without an account who opens the invitation link, **When** they complete the sign-up with the invited email, **Then** the account is born *Active* (email considered verified) and the membership is created.
5. **AC-5.5** — **Given** an authenticated user whose email differs from the invited one, **When** they try to accept the invitation, **Then** `EMAIL_MISMATCH` and no membership is created.
6. **AC-5.6** — **Given** an expired, revoked, already used or forged invitation token, **When** presented, **Then** it returns `TOKEN_INVALID_OR_EXPIRED` without distinguishing the reason.
7. **AC-5.7** — **Given** an email that is already an active member of the company, **When** an attempt is made to invite it, **Then** `ALREADY_MEMBER`.
8. **AC-5.8** — **Given** a pending invitation, **When** an Owner (or Administrator, if the invitation is for an Operator) revokes it, **Then** the invitation becomes *Revoked* and the token stops working.
9. **AC-5.9** — **Given** the active company, **When** an Owner/Administrator lists members and pending invitations, **Then** they see only those of their own company, and no token is shown; **And** an Operator receives `PERMISSION_DENIED`.
10. **AC-5.10** — **Given** the removal of a member, **When** completed, **Then** the membership becomes *Removed*, access is lost immediately (including ongoing sessions in that company) and the company data created by them is preserved.
11. **AC-5.11** — **Given** a member who is not the last Owner, **When** they decide to leave the company, **Then** the membership becomes *Removed*.
12. **AC-5.12** — **Given** a company with a single active Owner, **When** someone tries to demote them, remove them, or they try to leave, **Then** `LAST_OWNER_REQUIRED`; **And** under concurrent attempts (e.g., two Owners leaving at the same time) the company never ends up with zero Owners.
13. **AC-5.13** — **Given** a user with memberships in N companies, **When** they query "my companies", **Then** they receive only the companies in which they have an active membership, with their role in each.
14. **AC-5.14** — **Given** repeated attempts to accept invitations with invalid tokens, **When** the limit is exceeded, **Then** `AUTH_RATE_LIMITED`.

---

### User Story 6 - Password recovery and credential management (Priority: P2)

The user regains access when they forget the password and keeps their credentials secure.

**Why this priority**: necessary for continued operation (RF-004), but the product works without it in the first internal tests.

**Independent Test**: request a reset, complete it with a token, verify session revocation; change password and authenticated email.

**Acceptance Scenarios**:

1. **AC-6.1** — **Given** an existing email and a nonexistent one, **When** each requests a password reset, **Then** the responses are identical; the reset email is sent **only** to the existing one.
2. **AC-6.2** — **Given** a valid reset token and a new password that complies with the policy, **When** the reset is completed, **Then** the password changes, the token is consumed, **all** of the user's sessions are revoked, the account owner is notified by email, and the old password stops working.
3. **AC-6.3** — **Given** a reset token that is expired (>1 h), already used or superseded by a more recent request, **When** presented, **Then** `TOKEN_INVALID_OR_EXPIRED`.
4. **AC-6.4** — **Given** a valid token and a new weak password, **When** the reset is attempted, **Then** `VALIDATION_FAILED` and the token remains valid until it expires.
5. **AC-6.5** — **Given** an authenticated user, **When** they change the password providing the correct current password and a new one that complies with the policy, **Then** the password changes and the **other** sessions are revoked (the current one remains); **And** with a wrong current password it returns `AUTH_INVALID_CREDENTIALS` without changing anything.
6. **AC-6.6** — **Given** an authenticated user, **When** they request to change the email providing the password, **Then** the new address must be verified before it takes effect; the old one remains valid until confirmation; the old one is notified; **And** if the new email already belongs to another user, the response to the requester remains neutral and the change does not occur.
7. **AC-6.7** — **Given** sensitive actions (changing email, deleting account, deactivating company, promoting someone to Owner), **When** requested without valid password confirmation, **Then** they are rejected.
8. **AC-6.8** — **Given** repeated reset or verification-resend requests, **When** the limit is exceeded, **Then** `AUTH_RATE_LIMITED`.

---

### User Story 7 - Lifecycle of companies and users (Priority: P3)

Owners deactivate and reactivate companies; users close their accounts; the system completes deletions in a safe and auditable way.

**Why this priority**: necessary for LGPD compliance and for ending the commercial relationship, but later than the usage flow.

**Independent Test**: deactivate and reactivate a company; delete an account; simulate the passing of the deadline for the logical deletion of the company.

**Acceptance Scenarios**:

1. **AC-7.1** — **Given** an *Active* company, **When** the Owner deactivates it confirming the password, **Then** it becomes *Deactivated*, pending invitations are revoked, data is preserved and non-Owner members receive `COMPANY_NOT_ACTIVE` when operating in it.
2. **AC-7.2** — **Given** a *Deactivated* company within the reactivation period, **When** the Owner reactivates it, **Then** it returns to *Active* and the memberships and roles remain as they were; **And** after the period it can no longer be reactivated.
3. **AC-7.3** — **Given** a *Deactivated* company whose period has ended, **When** the system performs the deletion (logical, *soft delete*), **Then** the company becomes *Deleted*, the memberships are ended, the company can no longer be selected and no scoped operation reaches it, **and no data is removed**: company data, history and audit remain preserved; the **users remain** with their other memberships; and the transition generates a history record and an audit event.
4. **AC-7.4** — **Given** a user who is not the sole Owner of any company, **When** they request to delete the account confirming the password, **Then** the account becomes *Deleted* (logical deletion, *soft delete*): the password credential is revoked, the memberships are ended, the sessions are revoked and the account can no longer authenticate, **without data removal** (name and email remain stored, with no access through the application); the email is freed for a new sign-up; **And** history and audit are preserved, with the actor represented by an opaque identifier (and the request origin kept, FR-063).
5. **AC-7.5** — **Given** a user who is the sole Owner of a company, **When** they request to delete the account, **Then** `SOLE_OWNER_BLOCKS_DELETION`; they must first transfer ownership (promoting another Owner) or deactivate the company.
6. **AC-7.6** — **Given** an invalid transition (reactivating an already *Active* company, verifying an already *Active* user, accepting an already *Accepted* invitation, deactivating an already *Deactivated* company), **When** attempted, **Then** `INVALID_STATE_TRANSITION` and no side effect.
7. **AC-7.7** — **Given** a user *Pending verification* for more than 30 days, **When** the system runs the cleanup scheduled job, **Then** the user becomes *Deleted* (logical deletion, without data removal), the credential is revoked and the email is freed for a new sign-up.

---

### User Story 8 - History and audit (Priority: P3)

Every state change and every sensitive action leaves an immutable trail that can be queried by the company's managers.

**Why this priority**: required by the Constitution (X) and the PRD (RN-035); cross-cutting, but without it the product still "works".

**Independent Test**: perform one action of each type and verify the record; try to change/delete records; query as each role.

**Acceptance Scenarios**:

1. **AC-8.1** — **Given** any state change of a user, company, membership or invitation, **When** it occurs, **Then** exactly one immutable history record is generated with UTC date/time, previous state, new state and actor (user or system); **And** no operation exists that changes or deletes these records.
2. **AC-8.2** — **Given** a sensitive action (successful/failed login, logout, reset request and completion, password/email change, invitation, role change, removal, company edit/deactivation/reactivation/deletion, account deletion, active company switch), **When** it occurs, **Then** an audit event is generated without password, token or secret.
3. **AC-8.3** — **Given** events of companies A and B, **When** an Owner/Administrator of A queries the audit, **Then** they see only events of A; **And** an Operator receives `PERMISSION_DENIED`.
4. **AC-8.4** — **Given** the set of exposed operations, **When** verified, **Then** none allows editing or deleting history/audit.
5. **AC-8.5** — **Given** a user whose account was deleted, **When** their old events are queried, **Then** they appear with an opaque actor identifier, and **no API operation exposes the name or email of a deleted account**, maintaining the integrity of the history; the request origin (IP and agent) remains on the event (FR-063).

---

### Cross-cutting scenarios

- **AC-T.1** — **Given** any failure, **When** the API responds, **Then** the body follows the standard error format: stable code, message and per-field details (when applicable); never exposes internal details.
- **AC-T.2** — **Given** authentication, reset, invitation and verification operations, **When** the logs and events are inspected, **Then** no password, token or secret appears in them; and stored tokens are not usable by anyone with access only to the persisted data.
- **AC-T.3** — **Given** the administrative screens of this feature's flows, **When** manually verified (documented), **Then** they have associated labels, visible keyboard focus, adequate contrast, understandable error messages and work on a narrow screen.
- **AC-T.4** — **Given** the transactional emails (verification, reset, invitation, security notices), **When** inspected, **Then** they do not contain a password, contain only single-use, time-limited links, and an email delivery failure does not reveal to the requester whether the email exists and allows resending.
- **AC-T.5** — **Given** other modules, **When** they query the identity/tenancy public interface, **Then** they obtain the company state and the user's membership/role **without** accessing internal tables or types.

---

### Edge Cases

- **Race for the last Owner**: two Owners demoting themselves/leaving simultaneously — never zero Owners (AC-5.12).
- **Double submission** of company creation or sign-up — no duplication (AC-2.3, AC-1.2).
- **Different email on invitation**: logged-in user with another email tries to accept — `EMAIL_MISMATCH` (AC-5.5).
- **Session in a company that changes state**: membership removed, role demoted or company deactivated during the session — effect on the next request (AC-3.7, AC-7.1).
- **Tokens**: reused, expired, forged, or from a superseded earlier request — always `TOKEN_INVALID_OR_EXPIRED` without indicating the reason.
- **Email variations**: uppercase/lowercase and leading/trailing spaces are normalized; addresses with a `+tag` suffix are treated as distinct addresses.
- **Identifier of another company** in any part of the request — ignored for authorization purposes (AC-3.2).
- **Email change** to an address already in use, or that matches a pending invitation — neutral response; an invitation is only accepted by the account's verified email.
- **Last Owner deleting the account** — blocked (AC-7.5); a **company with no other members** requires prior deactivation.
- **Simultaneous invitations** from several companies to the same email — allowed (one pending per company+email pair).
- **Deactivated company**: Owner can still select it to view/reactivate; other roles cannot.
- **Times**: every record in UTC; presentation in local time is the interface's responsibility.
- **Password reset on an account pending verification** — allowed; does not change the verification state.
- **Reactivation after the period** — rejected; company is *Deleted*.
- **User without any membership** (e.g., removed from all companies) — remains valid; can create a company or accept an invitation.

---

## Requirements *(mandatory)*

### Functional Requirements

#### User accounts (RF-001)

- **FR-001**: The system MUST allow sign-up of users with email, password and display name, without requiring any other personal data.
- **FR-002**: The email MUST be normalized (removal of leading/trailing spaces; case-insensitive comparison), have a valid format, at most 254 characters, and be unique among non-deleted users.
- **FR-003**: The sign-up response MUST be neutral: identical for a new email and for an already registered email; in the latter case, no user is created and the email owner is notified by email.
- **FR-004**: The password MUST be 10 to 128 characters long, not appear in a common passwords list and not be equal to the email; there are no mandatory character composition rules. The same policy applies to password change and reset.
- **FR-005**: The password MUST NOT be stored in plain text, recoverable, displayed, logged or sent through any channel (RN-034).
- **FR-006**: Every signed-up user MUST be born *Pending verification*; the system MUST send a single-use verification link, valid for 24 h, and allow resending with a frequency limit.
- **FR-007**: A user *Pending verification* MUST be able to authenticate, view their own account and resend the verification, and MUST NOT be able to create a company or accept an invitation (except through the invitation-initiated sign-up, FR-032).
- **FR-008**: The user MUST be able to view and update their display name (1 to 120 characters).
- **FR-009**: The email change MUST require password confirmation and verification of the new address before taking effect; the old email MUST remain valid until confirmation and MUST be notified; the response MUST be neutral when the new email already belongs to another user.
- **FR-010**: The password change MUST require the current password, MUST revoke the user's other sessions and MUST notify them by email.

#### Authentication (RF-002, RF-003, RF-004)

- **FR-011**: The system MUST authenticate users by email and password (RF-002).
- **FR-012**: Authentication failures MUST be indistinguishable between "nonexistent email" and "incorrect password" (same code, status, body and observable behavior).
- **FR-013**: The system MUST rate limit authentication attempts progressively per account and per origin, with temporary (never permanent) lockout and an `AUTH_RATE_LIMITED` response, without allowing a third party to indefinitely prevent the account owner from signing in.
- **FR-014**: The session MUST be managed and revocable on the server, with an inactivity limit and an absolute duration limit, and MUST be protected against theft by script in the browser and against cross-site request forgery.
- **FR-015**: The state of the user, membership, company and role MUST be revalidated on every request; changes take effect from the next request, without requiring a new login.
- **FR-016**: The system MUST allow ending the current session, with immediate invalidation on the server (RF-003).
- **FR-017**: The system MUST allow ending all of the user's sessions.
- **FR-018**: The password reset request MUST have a neutral response, regardless of whether the email exists, and send the message only to existing emails (RF-004).
- **FR-019**: The reset token MUST be single-use, valid for 1 h, and only the most recent request MUST remain valid.
- **FR-020**: Completing the reset MUST apply the password policy, revoke **all** of the user's sessions, consume the token and notify the account owner; a weak password MUST NOT consume the token.
- **FR-021**: Sensitive actions — email change, account deletion, company deactivation and promotion of someone to Owner — MUST require confirmation of the user's password.

#### Companies (RF-005)

- **FR-022**: An *Active* user MUST be able to create a company by providing a name (1 to 120 characters); the company is born *Active*, the creator receives an *Owner* membership and the company becomes the session's active company.
- **FR-023**: Creation MUST be atomic (company and Owner's membership, or nothing) and idempotent by an idempotency key sent by the client (resubmissions do not create duplicate companies).
- **FR-024**: Every company MUST have an opaque, unique, non-sequential identifier.
- **FR-025**: Owner and Administrator MUST be able to view and edit the company name; Operator MUST be able only to view.
- **FR-026**: A user MUST be able to create more than one company; this specification imposes no limit (per-plan limits are out of scope).
- **FR-027**: The tenancy model MUST support 1 to N stores per company, with optional store context subordinate to the company; roles are assigned at the company level and apply to all of its stores; restricting access per store MUST be possible in the future without changing the meaning of the roles defined here. This feature MUST NOT create or expose store management.

#### Association of users with companies (RF-006)

- **FR-028**: A user MUST be able to have a membership with one or more companies; there is at most one active membership per (user, company) pair, with exactly one role.
- **FR-029**: Owner (any role) and Administrator (Operator only) MUST be able to invite by email with a defined role; inviting someone who is already an active member MUST fail with `ALREADY_MEMBER`.
- **FR-030**: The invitation MUST be bound to company, email and role; random, unpredictable, single-use token, valid for 7 days; at most one pending invitation per (company, email) pair — a new invitation revokes the previous one.
- **FR-031**: Acceptance MUST require an authenticated *Active* user whose verified email is the invitation's; otherwise `EMAIL_MISMATCH` (or `AUTH_EMAIL_NOT_VERIFIED`); success creates an active membership with the invited role.
- **FR-032**: A person without an account MUST be able to sign up from the invitation link, with the invited email; since the link was delivered to that address, the email MUST be considered verified and the membership created at the end of the sign-up.
- **FR-033**: Pending invitations MUST be revocable by whoever has permission to invite that role; an expired, revoked, used or nonexistent invitation MUST respond `TOKEN_INVALID_OR_EXPIRED`.
- **FR-034**: Owner and Administrator MUST be able to list members (with role and state) and pending invitations of the active company, never showing tokens.
- **FR-035**: Changing a member's role MUST be allowed only to the Owner, never on themselves.
- **FR-036**: Owner (any member) and Administrator (Operators only) MUST be able to remove members; any member MUST be able to leave the company; removal/leaving takes immediate effect (FR-015) and preserves the data created by the member.
- **FR-037**: Every *Active* company MUST have at least one active Owner; demoting, removing or allowing the last Owner to leave MUST fail with `LAST_OWNER_REQUIRED`, including under concurrency.
- **FR-038**: The user MUST be able to list their companies (active memberships and roles) and select the session's active company; the selection MUST be validated on the server against active memberships.
- **FR-039**: After authenticating: with no memberships, the user is directed to create a company/accept an invitation; with one, it is selected automatically; with several, they must choose.

#### Roles and permissions (RF-007)

- **FR-040**: The system MUST support exactly three fixed roles — Owner, Administrator and Operator —; custom roles are out of scope.
- **FR-041**: Every non-public operation MUST declare the required permission and be verified on the backend according to the permissions matrix (section "Roles and Permissions"); the default is to deny.
- **FR-042**: Permissions MUST be evaluated per company: the role in one company grants nothing in another.
- **FR-043**: There must be no privilege escalation: Administrator acts only on Operators; no one changes their own role; granting or promoting Owner is exclusive to Owner.
- **FR-044**: Permissions MUST have stable names consumable by other modules; the base matrix for future areas (section "Roles and Permissions") MUST be respected, and each following spec MUST declare the permissions of its operations without changing the role hierarchy.

#### Data isolation (RF-008, RN-002, RN-030)

- **FR-045**: The company context of every operation MUST derive exclusively from the authenticated context (session + validated membership), never from client-sent data.
- **FR-046**: Company or store identifiers sent by the client MUST NOT grant or widen access; they are ignored for authorization.
- **FR-047**: Resources of another company MUST be treated as nonexistent (`RESOURCE_NOT_FOUND` or lists without them) in read, write, delete and list.
- **FR-048**: Any access to company-scoped data without a company context MUST fail closed (error or empty), never return unfiltered data.
- **FR-049**: Every business entity MUST belong to a company (and to a store, when applicable); references between entities MUST be valid only within the same company.
- **FR-050**: When there is a store context, the system MUST validate that the store belongs to the active company.
- **FR-051**: The isolation rules MUST also apply to contexts without a user request: internal processes, scheduled tasks, emails, caches and exports require an explicit company and re-establish it for each unit of work.
- **FR-052**: Logs and metrics of company-scoped operations MUST carry request and company correlation, without secrets.
- **FR-053**: The module MUST expose, through a public interface, the company state and the user's membership/role to the other modules, without access to its internal tables or types.

#### Lifecycle (users and companies)

- **FR-054**: User, company, membership and invitation MUST have explicit states and transitions according to the lifecycle tables; invalid transitions MUST be rejected with `INVALID_STATE_TRANSITION`.
- **FR-055**: The user MUST be able to delete their own account (with password confirmation); the account becomes *Deleted* by logical deletion (no data is removed; name and email are left without access through the application), the credential is revoked, the memberships are ended, the sessions are revoked and the email is freed for a new sign-up; it is blocked if they are the sole Owner of any company (`SOLE_OWNER_BLOCKS_DELETION`).
- **FR-056**: The Owner MUST be able to deactivate the company (with password confirmation): the company becomes *Deactivated*, data preserved, pending invitations revoked, and only Owners can select it to view or reactivate.
- **FR-057**: The Owner MUST be able to reactivate a *Deactivated* company within the reactivation period.
- **FR-058**: The reactivation period of a *Deactivated* company MUST be 30 days. Once this period ends, the system MUST delete the company **logically** (*soft delete*): the company becomes *Deleted* and can no longer be selected, reactivated or operated, but **no data is physically removed**, including scoped data, history and audit (and, when they exist, orders and payments). The transition generates history and audit like any other (FR-062, FR-063). Retention and physical deletion of data of deleted companies are not part of this feature (see Assumptions).
- **FR-059**: The *Deleted* company MUST be treated by the other modules as inaccessible: the company context (FR-053) is never issued for it, so no module reads or writes its data. No module needs to implement data removal in this feature.
- **FR-060**: Deleting a company MUST NOT delete users; it only ends their memberships to that company.
- **FR-061**: Accounts *Pending verification* for more than 30 days MUST be logically deleted by the system (FR-055).

#### History and audit (RN-035)

- **FR-062**: Every state change of a user, company, membership and invitation MUST generate an immutable history record with UTC date/time, previous state, new state and actor (user or system).
- **FR-063**: Sensitive actions (list in AC-8.2) MUST generate immutable audit events, without secrets, containing actor, company (when applicable), UTC date/time and request origin (IP address and browser agent). The origin MUST be preserved together with the event and is **not** removed or changed under any circumstance, including account deletion (FR-055) and company deletion (FR-058), per the reviewer's decision recorded in Assumptions.
- **FR-064**: Owner and Administrator MUST be able to query the audit events of the active company, read-only, without access to events of other companies.
- **FR-065**: The logical deletion of an account MUST preserve the integrity of the history: the actor is referenced by an opaque identifier, and the application MUST NOT expose the name or email of a deleted account in any response.

#### Cross-cutting errors, security and quality

- **FR-066**: All failures MUST follow the standard error format (stable code, message, per-field details) according to this spec's error catalog.
- **FR-067**: All inputs MUST be validated and sanitized at the edge (type, size, format, allowed values).
- **FR-068**: Public endpoints of this feature (sign-up, login, verification resend, reset request and completion, invitation acceptance) MUST have rate limiting.
- **FR-069**: Logs, events and metrics MUST NOT contain passwords, tokens or secrets; persisted tokens MUST be unusable by anyone with access only to the stored data.
- **FR-070**: Transactional emails MUST NOT contain a password, MUST contain only single-use links with a deadline, and an email delivery failure MUST NOT reveal to the requester the existence of the email, while allowing resending.
- **FR-071**: The administrative screens of this feature's flows MUST be accessible (labels, keyboard focus, contrast, understandable messages) and responsive; frontend checks are only UX — authorization is always the backend's.

### Business Rules

- **BR-001**: Identity (user) is global; access to a company's data exists only through an active membership. The user is the **only** global entity in this spec (platform identity, not a business entity); membership, invitation, company and company audit events are company-scoped entities.
- **BR-002**: Every *Active* company has at least one active Owner (FR-037).
- **BR-003**: There is at most one active membership per (user, company) pair, with exactly one role.
- **BR-004**: Hierarchy: Owner > Administrator > Operator. Administrator only manages Operators; only Owner grants/promotes Owner; no one changes their own role.
- **BR-005**: The authorization decision uses the **current** state of user, membership, company and role on every request.
- **BR-006**: The tenant never comes from the client; lack of context fails closed.
- **BR-007**: A resource of another company is indistinguishable from a nonexistent resource. `PERMISSION_DENIED` only occurs within companies of which the user is an active member.
- **BR-008**: Invitations are nominal: bound to company, email and role; single use; valid for 7 days.
- **BR-009**: Sensitive actions require password confirmation (FR-021).
- **BR-010**: *Deactivated* company: only Owners select it and only to view/reactivate; the others receive `COMPANY_NOT_ACTIVE`. Any member can leave, subject to the last Owner rule.
- **BR-011**: Responses that would allow discovering whether an email exists (sign-up, reset, email change, login) are neutral.
- **BR-012**: End customers are not users and do not have an account on this platform.
- **BR-013**: History and audit are immutable; the logical deletion of accounts and companies does not change or remove any record.
- **BR-014**: All instants are recorded in UTC.
- **BR-015**: This feature does not handle monetary values.
- **BR-016**: What is delivered by email (verification, reset, invitation) is proof of possession of the address only for that purpose.

### Roles and Permissions

Roles are assigned **per company** (FR-042). ✔ = allowed; — = denied (`PERMISSION_DENIED`).

**Matrix for this feature**

| Operation | Owner | Administrator | Operator |
|---|:---:|:---:|:---:|
| View company data | ✔ | ✔ | ✔ |
| Edit company name | ✔ | ✔ | — |
| Deactivate / reactivate company | ✔ | — | — |
| List members and pending invitations | ✔ | ✔ | — |
| Invite / revoke invitation of **Operator** | ✔ | ✔ | — |
| Invite / revoke invitation of **Administrator** or **Owner** | ✔ | — | — |
| Change member role (never one's own) | ✔ | — | — |
| Remove **Operator** | ✔ | ✔ | — |
| Remove **Administrator** or **Owner** | ✔ | — | — |
| Leave the company (except last Owner) | ✔ | ✔ | ✔ |
| View company audit | ✔ | ✔ | — |

**Base matrix for future areas** (each later spec declares its named permissions and may detail them, **without changing the hierarchy**):

| Area (spec) | Owner | Administrator | Operator |
|---|:---:|:---:|:---:|
| Store configuration (002) | ✔ | ✔ | — |
| Catalog (003) | ✔ | ✔ | — |
| Orders: view, accept/reject, update status (006) | ✔ | ✔ | ✔ |
| Payments: configure accepted methods (007) | ✔ | ✔ | — |
| Payments: record confirmation on delivery (007) | ✔ | ✔ | ✔ |
| Delivery: manually update status (008) | ✔ | ✔ | ✔ |
| Customers: view (via orders/customers module) | ✔ | ✔ | ✔ |

### Lifecycle and Transitions

Every transition generates a history record (FR-062). Transitions not listed are invalid (`INVALID_STATE_TRANSITION`).

**User**

| From | To | Trigger | Actor |
|---|---|---|---|
| — | Pending verification | Sign-up | User |
| — | Active | Invitation-initiated sign-up (email proven by the link) | User |
| Pending verification | Active | Email verification | User |
| Pending verification | Deleted | No verification for more than 30 days | System |
| Pending verification / Active | Deleted | Account deletion | User |

**Company**

| From | To | Trigger | Actor |
|---|---|---|---|
| — | Active | Creation | User (becomes Owner) |
| Active | Deactivated | Deactivation | Owner |
| Deactivated | Active | Reactivation within the period | Owner |
| Deactivated | Deleted (logical deletion; no data is removed) | End of the reactivation period | System |

**Membership**

| From | To | Trigger | Actor |
|---|---|---|---|
| — | Active | Company creation, or invitation acceptance | User |
| Active | Removed | Removal, leaving, account deletion or company deletion | Authorized member / User / System |

*Re-entry of someone removed creates a new membership; the previous one remains in the history. A role change is an attribute of the membership and generates an audit event with the previous and new role.*

**Invitation**

| From | To | Trigger | Actor |
|---|---|---|---|
| — | Pending | Issuance | Owner/Administrator |
| Pending | Accepted | Valid acceptance | Invited user |
| Pending | Revoked | Revocation, new invitation for the same pair or company deactivation | Owner/Administrator / System |
| Pending | Expired | 7 days without acceptance | System |

### Error Catalog (functional contract)

Format: stable code + message + per-field details. The "Class" column indicates the expected REST category; final contracts are defined in the plan/OpenAPI.

| Code | Class | When |
|---|---|---|
| `VALIDATION_FAILED` | 422 | Invalid input (includes weak password); per-field details |
| `AUTH_INVALID_CREDENTIALS` | 401 | Incorrect email/password; incorrect password confirmation |
| `AUTH_SESSION_REQUIRED` | 401 | No session, ended or expired |
| `AUTH_RATE_LIMITED` | 429 | Attempt/frequency limit exceeded |
| `AUTH_EMAIL_NOT_VERIFIED` | 403 | Operation requires a verified email |
| `AUTH_COMPANY_NOT_SELECTED` | 409 | Company-scoped operation without an active company |
| `PERMISSION_DENIED` | 403 | Company member without the role's permission |
| `RESOURCE_NOT_FOUND` | 404 | Nonexistent **or** belonging to another company |
| `TOKEN_INVALID_OR_EXPIRED` | 400 | Verification/reset/invitation token invalid, expired, used, revoked or superseded |
| `EMAIL_MISMATCH` | 403 | Invitation acceptance by an email different from the invited one |
| `ALREADY_MEMBER` | 409 | Inviting someone who is already an active member |
| `LAST_OWNER_REQUIRED` | 409 | Action would leave the company without an Owner |
| `SOLE_OWNER_BLOCKS_DELETION` | 409 | Account deletion of a sole Owner |
| `COMPANY_NOT_ACTIVE` | 409 | Operation on a *Deactivated* company by someone who cannot |
| `INVALID_STATE_TRANSITION` | 409 | State transition not allowed |
| `IDEMPOTENCY_KEY_REUSED` | 409 | Idempotency key reused with a different body (FR-023; included in the plan) |
| `REQUEST_ORIGIN_REJECTED` | 403 | Unsafe-method request without a valid origin (CSRF protection; included in the plan) |
| `INTERNAL_ERROR` | 500 | Unexpected failure; no internal details, with `request_id` for correlation (included in the plan) |

### Exposed Operations (API v1 — functional surface)

Versioning `/api/v1` (Constitution VI). Paths and schemas are **indicative**; the definitive contract (OpenAPI) belongs to the plan. Company-scoped operations do **not** receive a company identifier as tenant authority (FR-045/046).

| Group | Operations | Access |
|---|---|---|
| Accounts | sign up; verify email; resend verification | Public (rate limit) |
| Session | authenticate; end session; end all sessions | Public (login) / Authenticated |
| Credentials | request reset; complete reset | Public (rate limit) |
| Own account | view; update name; change password; request/confirm email change; delete account | Authenticated |
| User's companies | create company (idempotent); list my companies; select active company | Authenticated |
| Active company | view; edit name; deactivate; reactivate | Authenticated + permission |
| Members | list; change role; remove; leave | Authenticated + permission |
| Invitations | issue; list; revoke; accept (by token) | Authenticated + permission / authenticated acceptance with rate limit |
| Audit | list events of the active company | Authenticated + permission |

### Key Entities *(include if feature involves data)*

- **User**: global identity. Attributes: opaque identifier, normalized email, display name, password credential (secret, never exposed), state, creation/verification instants.
- **Company (tenant)**: isolation boundary. Attributes: opaque identifier, name, state, creation/deactivation instants.
- **Membership**: (user, company) link with role and state. The only way to grant access to company data.
- **Invitation**: nominal offer (company, email, role, validity, state); single-use token.
- **Session**: revocable authenticated context of the user, with optional active company, creation/last use/expiration instants.
- **History record**: immutable transition (entity, previous/new state, actor, UTC instant).
- **Audit event**: immutable sensitive action (type, actor, company when applicable, UTC instant, origin, minimal data without secrets).
- **Store (future reference)**: only the concept of "store context subordinate to the company"; no entity or operations in this spec.

### Traceability Matrix

Each requirement has at least one verifiable acceptance scenario (Constitution XI).

| Requirement | Scenarios |
|---|---|
| FR-001 | AC-1.1 |
| FR-002 | AC-1.1, AC-1.2 |
| FR-003 | AC-1.2 |
| FR-004 | AC-1.3, AC-6.4 |
| FR-005 | AC-1.6, AC-T.2 |
| FR-006 | AC-1.1, AC-1.4 |
| FR-007 | AC-1.5 |
| FR-008 | AC-1.12 |
| FR-009 | AC-6.6 |
| FR-010 | AC-6.5 |
| FR-011 | AC-1.6 |
| FR-012 | AC-1.7 |
| FR-013 | AC-1.8 |
| FR-014 | AC-1.6, AC-1.10 |
| FR-015 | AC-3.7, AC-4.7 |
| FR-016 | AC-1.9 |
| FR-017 | AC-1.11 |
| FR-018 | AC-6.1 |
| FR-019 | AC-6.2, AC-6.3 |
| FR-020 | AC-6.2, AC-6.4 |
| FR-021 | AC-6.7, AC-4.4, AC-7.1 |
| FR-022 | AC-2.1 |
| FR-023 | AC-2.2, AC-2.3 |
| FR-024 | AC-2.7 |
| FR-025 | AC-2.8 |
| FR-026 | AC-2.5 |
| FR-027 | AC-2.6, AC-3.5 |
| FR-028 | AC-5.3, AC-5.7 |
| FR-029 | AC-5.1, AC-5.7 |
| FR-030 | AC-5.1, AC-5.2, AC-5.6 |
| FR-031 | AC-5.3, AC-5.5 |
| FR-032 | AC-5.4 |
| FR-033 | AC-5.6, AC-5.8 |
| FR-034 | AC-5.9 |
| FR-035 | AC-4.4 |
| FR-036 | AC-5.10, AC-5.11 |
| FR-037 | AC-5.12 |
| FR-038 | AC-3.3, AC-3.4, AC-5.13 |
| FR-039 | AC-3.9 |
| FR-040 | AC-4.1 |
| FR-041 | AC-4.1, AC-4.6 |
| FR-042 | AC-4.5 |
| FR-043 | AC-4.2, AC-4.3, AC-4.4 |
| FR-044 | AC-4.6 |
| FR-045 | AC-3.1, AC-3.4 |
| FR-046 | AC-3.2 |
| FR-047 | AC-3.1 |
| FR-048 | AC-3.6 |
| FR-049 | AC-3.5 |
| FR-050 | AC-3.5 |
| FR-051 | AC-3.6 |
| FR-052 | AC-3.8 |
| FR-053 | AC-T.5 |
| FR-054 | AC-7.6, AC-1.4 |
| FR-055 | AC-7.4, AC-7.5 |
| FR-056 | AC-7.1 |
| FR-057 | AC-7.2 |
| FR-058 | AC-7.3 |
| FR-059 | AC-7.3 |
| FR-060 | AC-7.3 |
| FR-061 | AC-7.7 |
| FR-062 | AC-8.1, AC-8.4 |
| FR-063 | AC-8.2 |
| FR-064 | AC-8.3 |
| FR-065 | AC-8.5, AC-7.4 |
| FR-066 | AC-T.1 |
| FR-067 | AC-2.4, AC-1.3, AC-T.1 |
| FR-068 | AC-1.8, AC-5.14, AC-6.8 |
| FR-069 | AC-T.2 |
| FR-070 | AC-T.4 |
| FR-071 | AC-T.3 |

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user completes sign-up, email verification and creation of the first company in under 5 minutes (excluding email delivery time), in at least 90% of usability test attempts.
- **SC-002**: 100% of the company-scoped resources exposed by this feature pass the two-company test (cross-company read, update, delete and list): zero improper accesses.
- **SC-003**: 100% of role changes, membership removals or company deactivations take effect already on the affected user's next request.
- **SC-004**: 100% of ended sessions (logout, end all, password reset, account deletion) are rejected on first reuse.
- **SC-005**: In no flow (sign-up, login, reset, email change) is it possible, through a difference in response, to discover whether an email is registered.
- **SC-006**: 100% of the listed state changes and sensitive actions generate exactly one history/audit record, verified by automated tests.
- **SC-007**: No *Active* company ever reaches zero Owners, not even under concurrent operations (zero violations in the concurrency tests).
- **SC-008**: A user who forgot the password regains access in under 3 minutes (excluding email delivery time), in at least 90% of test attempts.
- **SC-009**: During a lockout for excess attempts, 100% of additional attempts are refused.
- **SC-010**: Every functional requirement has at least one acceptance scenario traceable to an automated test or documented manual verification (complete traceability matrix).
- **SC-011**: Zero occurrences of password, token or secret in logs, audit events and emails in the automated checks.

---

## Assumptions

- **Authentication**: email + password is the only initial method; social login, SSO and multi-factor authentication are **out of scope** (PRD RF-002 speaks of "credentials").
- **Default parameters (configurable, initial values)**: email verification 24 h; password reset 1 h; invitation 7 days; progressive lockout after 5 consecutive failures; session inactivity limit of 7 days and absolute duration of 30 days; cleanup of unverified accounts after 30 days; reactivation of a deactivated company within 30 days (fixed by Q1). They may be adjusted in the plan without changing requirements, except the reactivation and the rule of logical deletion without data removal.
- **Logical deletion of the company (Q1 revision)**: the original decision (option A, physical deletion without retention) was replaced by logical deletion. After the reactivation period, the company becomes *Deleted* and inaccessible, but all of its data, history and audit remain in storage. There is no purge or physical removal in this feature, and there is no exception to the immutability of history (Constitution X).
- **Retention and physical deletion: outside this feature**: the retention period and the eventual physical deletion of data of deleted companies (including customers' personal data, orders and payments) will be defined in a future specification, after legal review, before specs 006 (orders) and 007 (payments). Until then, no data of a deleted company is erased.
- **Request origin** (IP and browser agent) in audit events is preserved for as long as the event exists, including after deletion of the actor's account or of the company. IP and agent remain linked to the actor's opaque identifier (reviewer's decision).
- **Point to validate with legal**: name, email and IP are personal data under the LGPD, and keeping them after account deletion may conflict with the data subject's right to deletion, unless a legal basis and period are defined. If the rule changes, the change is in FR-055 and FR-063 (and, for the IP, requires specific handling of immutability).
- **Roles**: three fixed roles; the matrix for future areas is a baseline that specs 002–009 detail.
- **Platform without back-office**: there is **no** platform operator/support role in this spec (no company suspension by the platform, no internal cross-company access, no impersonation). Any such capability would require a new spec and explicit approval (cross-company access risk; Constitution II and XV). Suspension for non-payment depends on the plans model (PRD §14, pending).
- **Multiple companies per user**: no limit in this spec; per-plan limits are left to the plans/billing spec.
- **Company data**: only the name is mandatory (minimization, LGPD). Tax ID (CNPJ), contact and address belong to future specs (store/billing), if needed.
- **User account deletion (revised)**: it is logical (*soft delete*), like the company's. Name and email remain stored in the deleted account and are not exposed by the application; the password credential is revoked (a secret, not data of the account owner to be retained). Email uniqueness applies only among non-deleted accounts (FR-002), so the email can be used in a new sign-up, and the deleted account is not reactivated in this feature. Retention and physical deletion are deferred to the future spec mentioned above.
- **Transactional email**: a channel for sending emails is available; delivery, reputation and the final text content are handled in the plan.
- **Role/removal notifications**: role changes and member removal generate audit, but no email to the affected person in this version.
- **End customers** remain without an account (checkout without registration); any customer account is a future spec, with approval.
- **Time zones**: storage in UTC; local display.

---

## Constitution Declarations

> Declarations required by the Constitution (Development Workflow and Quality Gates) for every specification.

| Required item | Declaration |
|---|---|
| **Affected tenants/stores** | Creates and is the basis of the company concept (`company_id`). Membership, invitation and company audit events are company-scoped. **User and session are global** (platform identity; see BR-001). Stores: only the optional `store_id` context subordinate to the company; no store management. |
| **States and transitions** | User, company, membership and invitation (tables in the section "Lifecycle and Transitions"). Role is an audited attribute. There is no order/payment/delivery state machine here. |
| **Financial impact** | None. Does not handle monetary values (BR-015). |
| **Personal data processed** | See table below. |
| **Endpoints (versioned)** | `/api/v1` — see "Exposed Operations". |
| **Verifiable acceptance criteria** | AC-1.1 to AC-8.5 and AC-T.1 to AC-T.5, with traceability matrix. |

**Personal data (LGPD)**

| Data | Declared purpose | Who accesses | Retention |
|---|---|---|---|
| Display name | Identify the user in the company's team | The user themselves; Owner/Administrator of shared companies | Kept, with no access through the application, after the logical deletion of the account (FR-055; legal review pending) |
| Email | Authentication, transactional communications, invitations | The user themselves; Owner/Administrator see the email of members and invitees of their own company | Kept, with no access through the application, after the logical deletion of the account (FR-055; legal review pending) |
| Password credential (secret) | Authentication | No one (never exposed) | Until account deletion |
| Request origin (IP and browser agent) in audit events | Security and incident investigation | Owner/Administrator of the event's company | For as long as the event exists; preserved after account or company deletion (FR-063; legal review pending) |

Data subject rights: **access** (viewing their own account), **correction** (name, email), **logical deletion** (FR-055), with retention and physical deletion pending a future spec. Data export and processing reports are outside this spec.

**Compliance with the Constitution (summary for review; the full Constitution Check belongs to the plan)**

| Principle | How the spec respects it |
|---|---|
| I Modular | Identity and Tenancy modules expose a public interface (FR-053); company context never issued for a deleted company (FR-059) |
| II Multi-tenancy | FR-045 to FR-053; two-company tests (SC-002) |
| VI REST | `/api/v1`, standard error format, error catalog |
| VII Security/LGPD | FR-004/005/012/013/067–071; minimization; data subject rights |
| IX/X Lifecycle/History | Transition tables; FR-062/063/065. No deviation: history and audit are never changed or removed (FR-058, FR-063, BR-013) |
| XI Tests | Traceability matrix; verifiable ACs |
| XIII Observability | FR-052/069 |
| XIV Simplicity | No queues, Redis or new services required by the spec |
| XV Controlled evolution | Explicit out-of-scope items; no platform back-office |

---

## Dependencies and Boundaries

**Dependencies**

- Transactional email channel (verification, reset, invitation, notices), accessed through an interface replaceable by a fake in tests (Constitution XII — implementation decision in the plan).
- Retention policy (PRD §14): this feature adopts logical deletion without data removal (FR-058); retention and physical deletion are left to a future spec, with legal review before specs 006 and 007 (see Assumptions).
- Constitution v1.0.0 and project rules.

**What this feature delivers to the other modules**

- Validated company context (and optional store context), to be used by all data access.
- Public interface for company state and user membership/role (FR-053).
- Isolation mechanism and convention: mandatory two-company test for every new company-scoped resource (starting from spec 002).
- Base permissions matrix by role (FR-044).
- Guarantee that a *Deleted* company never yields a company context (FR-059).

**Out of scope (do not implement, do not sketch)**

- Store management, slug and the rule of one active store per company (spec 002).
- Catalog, cart, checkout, orders, payments, delivery, tracking (specs 003–009).
- Registration/management/assignment of drivers, driver app, GPS tracking, marketplace with several companies in the same public store (Constitution prohibitions).
- End customer accounts.
- Social login/SSO, multi-factor authentication, custom roles, API keys/integrations, avatar/notification preferences.
- Platform back-office/support, suspension for non-payment, impersonation, plans and billing.
- Export of company or user data.
- Implementation decisions (framework, hash algorithm, session/token format, database schema, libraries) — they belong to the plan.

**Security boundaries**

- No client-supplied identifier grants access to a company/store (FR-045/046).
- No operation of this feature allows cross-company data access, neither by users nor by internal processes.
