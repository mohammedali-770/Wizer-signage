# Security Model

> **Phase 0 — Plan.** This document specifies the authentication, authorization, and
> account-security model. Each control is tagged with the phase in which it is implemented
> (see [roadmap.md](./roadmap.md)); the rules are binding as designed.

## 1. Roles & capability matrix

Wizer Signage defines five roles. **Super Admin** is a platform-level role (cross-tenant,
see [multi-tenancy.md](./multi-tenancy.md)); the other four are scoped to a single company
and, where relevant, to specific locations.

| Role                 | Scope                   | Summary                                                                                                                        |
| -------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Super Admin**      | Platform (all tenants)  | Operates the platform: provisioning, support, billing oversight, ApkVersion management, cross-tenant access. **2FA required.** |
| **Company Admin**    | One company             | Full control of their company: users, locations, screens, content, schedules, billing.                                         |
| **Location Manager** | Assigned location(s)    | Manages screens, content scheduling, and commands. See the note on assigned locations below.                                   |
| **Content Manager**  | One company (content)   | Uploads/organizes content, builds playlists/schedules; no user or billing administration.                                      |
| **Viewer**           | One company (read-only) | Read-only dashboards, reports, and status; cannot make changes.                                                                |

### Capability matrix

Legend: ✅ allowed · 🔸 limited / own-scope only · ❌ denied.

| Capability                        | Super Admin | Company Admin | Location Manager | Content Manager | Viewer |
| --------------------------------- | :---------: | :-----------: | :--------------: | :-------------: | :----: |
| Manage platform / other tenants   |     ✅      |      ❌       |        ❌        |       ❌        |   ❌   |
| Manage company settings & billing |     ✅      |      ✅       |        ❌        |       ❌        |   ❌   |
| Manage users & roles (in company) |     ✅      |      ✅       |        ❌        |       ❌        |   ❌   |
| Manage locations                  |     ✅      |      ✅       |  🔸 (assigned)   |       ❌        |   ❌   |
| Pair / manage screens             |     ✅      |      ✅       |  🔸 (assigned)   |       ❌        |   ❌   |
| Upload / manage content           |     ✅      |      ✅       |  🔸 (assigned)   |       ✅        |   ❌   |
| Build playlists & schedules       |     ✅      |      ✅       |  🔸 (assigned)   |       ✅        |   ❌   |
| Send remote commands              |     ✅      |      ✅       |  🔸 (assigned)   |       ❌        |   ❌   |
| Trigger emergency broadcast       |     ✅      |      ✅       |  🔸 (assigned)   |       ❌        |   ❌   |
| View reports / proof-of-play      |     ✅      |      ✅       |  🔸 (assigned)   |       ✅        |   ✅   |
| View audit / login logs           |     ✅      |      ✅       |        ❌        |       ❌        |   ❌   |

**Assigned locations are not yet enforced everywhere.** 🔸 (assigned) is the intended scope of
a Location Manager. Today only emergency broadcasts check the assignment (`UserLocation`); for
every other row the role guard applies and a Location Manager can act on any location **of
their own company**. The tenant boundary is not affected.

Permissions are enforced server-side by role/permission guards in the API; the dashboard
hides unavailable actions but the API is the source of truth. Roles always combine with
the tenant scope — a Company Admin can only ever act within their own `companyId`.

## 2. Authentication

- **Email + password** primary login. _(Phase: Auth)_
- **Invitations** — admins invite users by email; invitation links **expire after 3 days**.
  Accepting an invite sets the user's password (and 2FA, if required by role). _(Phase: Auth)_
- **Password reset** — self-service via emailed, time-limited single-use token. _(Phase: Auth)_
- **Two-Factor Authentication (2FA)** — TOTP **authenticator app** plus one-time
  **backup codes** issued at enrollment. **2FA is REQUIRED for every Super Admin** and
  optional (admin-enforceable) for other roles. _(Phase: Auth/2FA)_
- **Changing the second factor re-authenticates.** `POST /auth/2fa/setup`,
  `/enable` and `/disable` each require the user's **password** in the request
  body, and — when the account already has 2FA on — a **current TOTP or backup
  code** as well. A bearer token proves a session exists, not that the person
  holding it is the account owner: without this, a stolen token could enroll an
  attacker's authenticator, which survives the victim's password reset, or
  silently replace an existing one and destroy its backup codes. Failed attempts
  count toward the same lockout threshold as a failed login, so the endpoints
  cannot be used as an unlimited password oracle. _(Phase: Auth/2FA)_
- Email delivery uses the `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`,
  `SMTP_FROM` environment variables (see [environment-variables.md](./environment-variables.md)).

### Tokens

- Access/refresh tokens are JWTs signed with `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET`
  and expire per `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL`. Access tokens carry the principal
  and `companyId`; tenant context is derived from the token, never the client.
- Devices authenticate with a separate **device token** bound to the paired screen (see
  [pairing-guide.md](./pairing-guide.md)).

## 3. Password policy

_(Phase: Auth)_

- Minimum **10 characters**.
- Must include **upper-case, lower-case, a number, and a symbol**.
- **Block weak/common passwords** (dictionary / breached-password list).
- **Prevent immediate reuse** — a new password cannot equal the current/most-recent
  password(s).
- Passwords are stored only as strong one-way hashes (e.g. Argon2/bcrypt); plaintext is
  never logged or persisted.

## 4. Account lockout

_(Phase: Auth)_

- **7 failed login attempts** lock the account for **15 minutes** (automatic unlock after
  the window).
- A locked-out **Super Admin** can additionally require **manual unlock** by another Super
  Admin, rather than relying solely on the timed window.
- Lockouts and failed attempts are recorded for audit and alerting.

## 5. Sessions

_(Phase: Auth/Sessions)_

- **30-minute inactivity auto-logout** — sessions expire after 30 minutes of inactivity
  (`SESSION_INACTIVITY_TIMEOUT_MINUTES`, default `30`).
- **Active sessions view** — users (and admins) can see their active sessions with device,
  IP, and last-activity metadata.
- **Remote session termination** — a user can revoke a session, and admins can terminate a
  user's sessions (forced sign-out), e.g. on suspected compromise.

## 6. Login & audit logging, suspicious-login alerts

_(Phase: Auth + Audit)_

- **Login logs** capture successes and failures (timestamp, IP, user agent, outcome).
- **Audit logs** (`ActivityLog`) record security-relevant and tenant-significant actions
  (user/role changes, content/schedule changes, command dispatch, billing changes,
  cross-tenant Super Admin actions).
- **Suspicious logins are RECORDED but never surfaced.** `LoginEvent.suspicious`
  is set to true on three paths — an attempt against a locked account, a password
  failure that trips the lockout threshold, and a failed second factor — so the
  data is real. What does not exist is anything that READS it: no alert, no
  notification, no dashboard view, no export, no query. There is also no anomaly
  detection of the kind usually meant by the phrase (new device or location,
  impossible travel); "suspicious" here means only those three mechanical
  conditions.
  Repeated failures ARE acted on, by account lockout (§ Account lockout), not by
  notification. So: the flag is a forensic breadcrumb you can query by hand after
  an incident, not a control that will tell you an incident is happening.
  This entry has now been wrong twice. It first claimed the alerts existed; the
  correction then over-shot and claimed the flag was never set at all. The
  behaviour above is pinned by tests in `auth.service.spec.ts` so a third version
  cannot drift unnoticed.
- Logs are tenant-scoped (except platform-level Super Admin actions) and retained per the
  retention defaults in [database-schema.md](./database-schema.md) (90 days for logs).

## 7. Last-Super-Admin protection

- The platform **prevents deleting or disabling the last active Super Admin**. Any
  operation (delete, deactivate, role change, lockout-induced disable) that would leave
  **zero active Super Admins** is rejected. This guarantees the platform can always be
  administered.

## 8. Transport, SSL & secrets

- **All traffic is HTTPS.** Nginx terminates TLS using **Let's Encrypt** certificates
  and proxies to the dashboard and the API (see
  [production-deployment.md](./production-deployment.md)). Players are HTTPS clients
  too — they poll the same API; there is no separate socket transport.
- **HSTS** and secure cookie attributes are set.
- **Secrets** (`JWT_*`, `SUPABASE_SERVICE_ROLE_KEY`, `SMTP_PASSWORD`, `MAP_API_KEY`,
  database URLs) are supplied via environment variables / a secrets manager — **never**
  committed to the repository. `.env.example` documents names only, not values.
- `SUPABASE_SERVICE_ROLE_KEY` is used **only** server-side (API); it is never exposed to
  the dashboard or the player. Only `NEXT_PUBLIC_*` values may reach the browser.
- `CORS_ORIGINS` restricts which origins may call the API.

## 9. Dependency advisories

CI runs `pnpm audit --prod --audit-level=high`, so **high and critical findings fail the
build** while moderate and low ones are reported by a separate non-blocking step. That
threshold keeps the gate actionable, but it means moderates need a deliberate pass —
they will not stop a merge on their own.

`pnpm audit --prod` currently reports **no known vulnerabilities**, and there are no
accepted exceptions.

Transitive advisories are pinned through `pnpm.overrides` in the root `package.json`
rather than by waiting for the intermediate package to re-release. Each entry is
range-scoped (`"pkg@<fixed": "^fixed"`) so it applies only to the vulnerable range and
lapses on its own once the dependency catches up.

| Advisory                                                                   | Override           | Notes                                                                                        |
| -------------------------------------------------------------------------- | ------------------ | -------------------------------------------------------------------------------------------- |
| `file-type` ASF loop + ZIP bomb                                            | `^21.3.4`          | `@nestjs/common` loads it via a dynamic `import()`, so an ESM-only v21 is fine               |
| `uuid` v3/v5/v6 bounds check                                               | `^11.1.1`          | Last line still shipping a CJS build — `exceljs` does `require('uuid')`; v14 is ESM-only     |
| `js-yaml` flow-collection, merge-key and `!!omap` DoS                      | `^5.4.1`           | Reached via `@nestjs/swagger` 11; the separate 4.x entry does not cover the 5.x range        |
| `qs` array-limit bypass + isBuffer DoS                                     | `^6.16.1`          | **Active.** Express 5, `body-parser` 2.x and `superagent` all resolve through it — see below |
| `multer` DoS trio (field names, FD leak, array index)                      | `^2.5.0`           | Pinned above `@nestjs/platform-express`, which still requests 2.2.0                          |
| `sharp` libheif vulnerabilities                                            | `^0.35.5`          | Transitive via `next`; moves with it rather than independently                               |
| `body-parser` limit bypass                                                 | `^1.20.6`          | Dormant — Express 5 uses body-parser 2.x; kept in case a 1.x dependent reappears             |
| `body-parser` 2.x limit handling                                           | `^2.4.0`           | Active: Express 5                                                                            |
| `proxy-addr` client address spoofing (critical)                            | `^2.0.8`           | Active: Express resolves `req.ip` through it, which rate limits and lockout records use      |
| `source-map-js` DoS                                                        | `^1.2.2`           | Reached via `postcss`                                                                        |
| `unzipper` path handling                                                   | `^0.12.5`          | Reached via `exceljs`                                                                        |
| `ws` DoS                                                                   | `^8.23.0`          | Also a direct dependency of the API                                                          |
| `semver` 7.x range ReDoS                                                   | `^7.8.6`           | Reached via `jsonwebtoken`                                                                   |
| `handlebars`, `cross-spawn`, `fast-uri`, `browserslist`, `js-yaml` 3.x/4.x | see `package.json` | Build and test tooling only, never shipped                                                   |

Dormant entries are deliberately left in place. They cost nothing, and removing one would
silently drop the protection if some future dependency pulls the old major back in.

**A dormant entry can wake up, and a fixed version can stop being fixed.** The `qs` entry
was recorded here as dormant at `^6.15.3` on the reasoning that Express 5 already resolved
above the vulnerable range. Two later advisories moved that range up to include 6.15.3
itself, so the override was pinning a version that had since become vulnerable, and Express
5 — via `body-parser` 2.x — was exactly what would have pulled it. Re-read the whole table
whenever this list changes, not only the row being edited: every `^fixed` here is a floor
that some future advisory can invalidate.

### Adding an override

Scope the key to the vulnerable range (`"pkg@<fixed": "^fixed"`) rather than pinning the
package outright, and choose the version by what the _dependents_ can actually load rather
than by what is newest — `uuid` stops at 11 because `exceljs` does `require('uuid')` and
v14 is ESM-only for Node. Then exercise the affected code path: a version number moving is
not evidence that anything still works.

## 10. Implementation phasing

| Control                                                     | Implemented in      |
| ----------------------------------------------------------- | ------------------- |
| Roles & guards, tenant scoping                              | Auth / Tenant phase |
| Email+password, invitations, password reset                 | Auth phase          |
| Password policy, lockout                                    | Auth phase          |
| 2FA (authenticator + backup codes), Super Admin enforcement | Auth/2FA phase      |
| Sessions (inactivity, active-sessions, remote termination)  | Sessions phase      |
| Login/audit logs, suspicious-login alerts                   | Audit phase         |
| Last-Super-Admin protection                                 | Auth phase          |
| SSL/HSTS, secrets handling                                  | Deployment phase    |

See [roadmap.md](./roadmap.md) for exact phase numbers.

## Related docs

- [multi-tenancy.md](./multi-tenancy.md) · [architecture.md](./architecture.md) ·
  [database-schema.md](./database-schema.md) · [environment-variables.md](./environment-variables.md)
