# eGrađanin FBiH — code audit and hardening report

## Scope and verification level

Reviewed the supplied `eGradjaninFBiH-v1.3(1).zip` (51 source/content files). This was a source-level review and targeted hardening pass. The execution environment used for this work does **not** contain the .NET SDK (`dotnet` command unavailable), so compilation, EF migration generation, automated tests, and browser-level verification could not be run. This package must therefore be treated as a hardened development candidate, **not as certified production software**.

## Changes applied

1. **Production startup guard:** development-only `EnsureCreated` and demo data seeding; non-development startup now requires EF Core migrations and applies them. This prevents a public deployment from silently creating an unmanaged schema or provisioning well-known demo administrator credentials.
2. **Demo credentials:** seeded administrator, registrar, and citizen accounts are now created only in Development.
3. **Cookie security:** authentication cookies are HttpOnly, Secure-only, SameSite=Lax, and have a 30-minute expiration.
4. **Antiforgery cookie:** Secure, HttpOnly and SameSite=Strict; the configured request header is retained.
5. **Rate limiting:** global fixed-window request limiter (120 requests/minute per authenticated identity or remote IP) with HTTP 429 rejection.
6. **Security headers:** adds nosniff, frame denial, referrer policy, and a restrictive permissions policy.
7. **Open redirect protection:** login honours a return URL only when ASP.NET confirms it is local.
8. **Registration failure handling:** checks Citizen role assignment and deletes the newly created account if role assignment fails, rather than signing in a partially provisioned account.
9. **Role management safeguards:** validates role names, prevents an administrator from accidentally removing their own administrator role, checks Identity operation results, and attempts to restore previous roles if the new role assignment fails.
10. **Upload storage:** generated opaque filenames, `FileMode.CreateNew`, async copy with request cancellation, and forced attachment download as `application/octet-stream` to avoid rendering untrusted uploads inline on the app origin.
11. **Container configuration:** Docker Compose now runs the app in Production and refuses to use a hard-coded fallback database password; `POSTGRES_PASSWORD` must be supplied.
12. **Repository hygiene:** expanded `.gitignore` for test output, certificates, and local secret files.

## Important issues found that remain before real production deployment

- **No EF Core migrations are included.** Production startup intentionally stops until reviewed migrations exist. Generate and review migrations against the intended database provider, then test both a fresh install and an upgrade from the current schema.
- **Upload validation is insufficient for sensitive public-sector use.** The current controller checks extension and size, but does not inspect file signatures/content, scan for malware, enforce quotas, or use object storage. Add content-type/signature validation, antivirus scanning, retention controls, and private durable storage before public exposure.
- **Workflow/payment atomicity:** request creation, attachment persistence, payment creation, notifications, and audit events span multiple saves. Refactor into an explicit transaction and handle orphaned upload cleanup on failures.
- **Payment is a demo simulation only.** It must never be represented as a real payment integration.
- **Identity policy needs production review:** email confirmation is disabled, MFA is not configured, and the app has no verified government e-ID integration. Consider confirmed email, MFA for staff/admins, stronger password policy, lockout tuning, and account recovery controls.
- **Admin role change workflow:** multi-role changes are not transactional at the database level. Consider a dedicated role-management service and audit the before/after roles with actor ID.
- **Audit log privacy:** details currently include operational data and are not protected against tampering/retention abuse. Define retention, access policy, integrity protection, and avoid storing personal data in log details.
- **QR verification:** verification tokens are bearer identifiers. Add expiry/revocation and expose the minimum possible public fields; use trusted forwarded-host configuration when generating external URLs behind a reverse proxy.
- **Operational readiness:** configure HTTPS termination, trusted proxy headers, health checks, structured logs, monitoring/alerts, backups and restore drills, database least privilege, secrets manager, deployment rollback, and a data retention/deletion policy.
- **Legal/data protection:** do not process real JMBG, identity documents, criminal-record data, or other sensitive personal data until legal basis, DPIA, processor agreements, access controls, encryption, and incident response are approved.
- **Tests and CI:** add unit/integration tests for role authorization, ownership checks, status transitions, duplicate payment calls, uploads, QR verification, and database migrations; run them in CI on every change.

## Known source-level risk observations

- `EnsureCreated` was previously used for all environments; it bypasses migrations and is unsafe as a production schema lifecycle strategy.
- Predictable demo credentials were previously provisioned unconditionally.
- Admin role changes previously ignored Identity failures and could remove the actor's own admin role.
- Login previously ignored `returnUrl`, so local return navigation was not implemented; the new implementation accepts only local destinations.
- Uploaded files were previously served with a PDF inline content type based on the original filename extension; now they are forced downloads. Extension checks alone are still not sufficient malware/content validation.
- Several data workflows use multiple independent `SaveChangesAsync` calls and can leave partial state after failures.

## How to proceed

1. Install the .NET 10 SDK and run `dotnet restore` and `dotnet build -c Release`.
2. Add EF Core Design tooling and create provider-specific migrations; test SQLite and PostgreSQL separately if both are supported.
3. Add and run automated tests before deployment.
4. Configure a real production secret store and set `POSTGRES_PASSWORD`; never commit `.env` or credentials.
5. Deploy first to a staging environment with synthetic data, verify backups/restores and security controls, then conduct an independent security review.

## Final assessment

The changes reduce several avoidable risks and make unsafe production startup fail visibly instead of silently using demo defaults. The app remains a demonstration workflow: it is not yet a production-grade government service and must not be used for real citizen records or legally binding transactions until the outstanding items above are completed and independently tested.
