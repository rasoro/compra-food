# ADR-0001: Opaque server-side session instead of JWT

- **Status**: Proposed (awaiting reviewer approval)
- **Date**: 2026-12-02
- **Origin**: spec `001-identity-tenancy` (FR-014 to FR-017, FR-069, SC-003, SC-004), `research.md` R3 and R4
- **Constitution principles**: VII (Security and Privacy), XIV (Operational Simplicity), XV (Controlled Evolution)

## Context

Feature 001 requires that a User's access reflect the current state of the system on the **next request**:

- Revoke Sessions on logout, "end all", password change or reset, and Account deletion (FR-016, FR-017, SC-004).
- Reflect Membership removal, Role change, and Company state change without a new login (FR-015, BR-005, AC-3.7).
- Not hand out usable Sessions to anyone who obtains a copy of the database (FR-069).

The frontend is an SPA served from the same origin as the API (Constitution IV and VI). In this feature there is no mobile client
or third-party integration that authenticates through the API. The Constitution (XIV) forbids Redis, queues, and distributed
infrastructure without proven need, and the storage already available is PostgreSQL.

## Decision

Adopt an **opaque Session stored on the server**, without JWT:

1. **Token**: 256 random bits (`crypto/rand`), delivered in a `__Host-session` cookie with `HttpOnly`, `Secure`,
   `SameSite=Lax`, and `Path=/`. The `__Host-` prefix prevents subdomains from overwriting the cookie.
2. **Persistence**: the server stores only the **SHA-256** of the token (`sessions.token_hash`), never the token in plain text.
3. **Validation on every request**: the server looks up the Session and, in the same operation, the active Membership, the Role, and the
   state of the User and the Company. Role and permissions are never cached in a cookie or in a token.
4. **Validity**: maximum inactivity of 7 days and absolute duration of 30 days. `last_used_at` is written at most
   once every 5 minutes to limit writes.
5. **Immediate revocation**: `revoked_at` on the Session. Password change and reset revoke the other Sessions; Account
   deletion revokes all of them.
6. **CSRF**: on unsafe methods with a Session cookie, require `Origin` equal to a configured origin (or
   `Sec-Fetch-Site: same-origin`); otherwise, `REQUEST_ORIGIN_REJECTED` (403). `SameSite=Lax` is the second layer.
7. **No refresh token and no bearer token** in this feature.

## Alternatives considered

| Alternative | Why it was rejected |
|---|---|
| **Stateless JWT** | Revocation and Role changes only take effect when the token expires. To meet FR-015 and SC-003 the state would have to be queried on every request, which cancels the benefit of being stateless. |
| **JWT with a blocklist** | Reintroduces server-side state and complexity (keys, rotation, expiration, list) with no benefit over the opaque Session. |
| **Short-lived JWT with refresh token** | Two credentials to protect and revoke, a window of improper access equal to the JWT lifetime, and more frontend code. |
| **Session in Redis** | Forbidden by Constitution XIV without proven need; PostgreSQL handles the expected volume. |
| **Synchronized CSRF token** | More state and more frontend code; origin verification is enough for a same-origin SPA. |

## Consequences

**Positive**
- Revocation and Role changes take effect on the next request, with no expiration window.
- A database leak does not hand out usable Sessions, since only the hash is stored.
- No management of signing keys, rotation, or algorithms; less error surface.
- Simple operation: no infrastructure beyond PostgreSQL.

**Negative and accepted risks**
- Every authenticated request reads the database. The query is by primary key and index, and is acceptable for the current stage.
  If measurements show a bottleneck, the decision on caching or another storage must get a new ADR.
- Authentication is cookie-based and restricted to browsers. **Non-browser clients** (mobile app, integrations) will require
  a new ADR to define their own credentials.
- Origin verification must be kept on every unsafe route. A new route without the verification would be a security
  defect, and the route contract test (task T056) checks this.
- Horizontal scaling of the API is possible without sticky Sessions, since the state is in the shared database.

## Reversal

Switching to another mechanism is confined to the `identity` module (authentication middleware and Session
repository), since the rest of the system consumes only the authenticated principal and the `Scope` (ADR-0002). A change
requires a new ADR that supersedes this one.

## References

- `specs/001-identity-tenancy/research.md`: R3 (Session) and R4 (CSRF)
- `specs/001-identity-tenancy/data-model.md`: §1.2 (`sessions`)
- `specs/001-identity-tenancy/spec.md`: FR-014 to FR-017, FR-069, BR-005, SC-003, SC-004
