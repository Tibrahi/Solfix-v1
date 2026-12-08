# Implementation Prompt: Secure Authentication, Configurable Admin Route, and Recovery

Implement a complete authentication experience for Solfix as part of the Next.js App Router application. Read [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md) for the application stack and [`frontend-content-preservation-prompt.md`](./frontend-content-preservation-prompt.md) for brand, copy, and existing routes.

Use the established target architecture: Next.js App Router, TypeScript, Neon PostgreSQL, Drizzle, and Better Auth with its current stable Drizzle-compatible email/password, email-verification/OTP, TOTP two-factor, and backup-code capabilities. Verify the installed version's official API and security guidance before implementation; do not invent plugin APIs. Use a configured transactional email provider (Resend is the recommended default) through a small server-only email service. Never add credentials to client code or commit real secrets.

Deliver working pages, database schema/migrations, email templates, secure server-side authorization, tests, and setup documentation. Do not stop at UI mockups.

## 1. Product and registration boundaries

The application has three distinct registration/authentication concepts. Keep them separate:

1. **Course applicant form** — the existing public `/register` page creates a course application; it is not an account signup and must remain available without login.
2. **General user account** — a person can create an account through public email-and-password signup, verify their email with a one-time email OTP, then sign in to the user-facing account area.
3. **Administrator account** — never permit unrestricted public admin self-registration. Bootstrap the first admin through a secure one-time CLI/seed process or an environment-configured initial bootstrap. Subsequent admin accounts must be created through an invitation issued by an authorized admin. Every invited admin verifies email and enrolls mandatory MFA before any dashboard access.

The existence of a course application must not automatically create a login account, and creating a general account must not silently submit a course application.

## 2. Configurable, non-default admin authentication path

The admin authentication entry path must be controlled by a server-only environment variable:

```dotenv
ADMIN_AUTH_PATH=solfix-admin-login
```

Requirements:

- Treat `ADMIN_AUTH_PATH` as a URL path segment (or a validated path without a leading slash), not a password, token, or authentication mechanism.
- Normalize/validate it at server startup: allow safe path characters, reject empty values, path traversal, query/hash fragments, encoded separators, and reserved routes such as `/register`, `/api`, and `/admin/dashboard`.
- Do not silently fall back to a public conventional login URL if the variable is missing or invalid. Fail safely with an operational configuration error, without exposing secrets.
- The value must be read only on the server and must not be copied to `NEXT_PUBLIC_*`, client bundles, public configuration JSON, navigation links, page metadata, robots directives, or sitemap entries.
- Route requests through a server-side catch-all/rewrite strategy compatible with the installed Next.js version. Render the admin auth flow only when the request path exactly matches the configured path or an explicitly supported child route. All other unknown paths return a real not-found response.
- Support auth subflows beneath the configured path, for example:
  - `/${ADMIN_AUTH_PATH}` — admin sign-in.
  - `/${ADMIN_AUTH_PATH}/verify-email` — email verification/onboarding challenge.
  - `/${ADMIN_AUTH_PATH}/mfa` — TOTP challenge.
  - `/${ADMIN_AUTH_PATH}/forgot-password` and `/${ADMIN_AUTH_PATH}/reset-password` — admin password recovery.
  - `/${ADMIN_AUTH_PATH}/mfa-recovery` — backup-code recovery.
- A change to `ADMIN_AUTH_PATH` must take effect after a documented application restart/redeployment without a source-code edit. The old path must stop rendering the admin auth page. Existing authenticated sessions are governed by session policy, not by whether the old login path is known.
- Do not expose the path in public navigation or marketing copy. Do not put the path itself in server logs or error messages.

**Critical security rule:** a non-obvious URL is only a way to reduce casual discovery. It is not authorization. Protect every admin page, server action, route handler, export, settings mutation, upload, and data query with server-validated admin identity, active account status, and completed MFA. A direct request to a guessed dashboard/API path must still be denied without a valid authenticated admin session.

Add `noindex, nofollow` metadata and exclude admin routes from the sitemap as defense in depth, not as access control.

## 3. Authentication page layout

Build a shared, polished authentication shell used consistently for sign-in, registration, OTP verification, MFA enrollment/challenge, forgot/reset password, and recovery:

- **Left panel:** Solfix logo/brand, “Solfix Tech Company,” a concise description grounded in existing copy, such as **Board Level Repair Academy - Training the next generation of professional laptop, motherboard, and cellphone repair technicians in Rwanda.** It may include a non-interactive visual from existing repair imagery. Do not add made-up reviews, instructor claims, outcomes, or statistics.
- **Right panel:** the active page's form, short instructions, validation and server feedback, submit/secondary actions, and links between relevant auth steps.
- On desktop, use a balanced split layout with readable constrained widths. On mobile, stack the panels and prioritize the form without clipping or hiding the Solfix identity.
- Retain Solfix's black/white/gray design character, restrained red accent, existing Inter font, Tailwind design tokens, and Google Material Symbols Rounded (if already adopted).
- Use semantic headings and labels, visible keyboard focus, accessible password visibility controls, correct input autocomplete values, and accessible OTP inputs.
- Do not show admin-specific links or account information in public marketing navigation.

The shared shell must not create one giant client component. Keep server authorization and server-side rendering at the route boundary, and isolate interactive form controls into small client components.

## 4. General-user account signup and email OTP

Provide a distinct route such as `/account/register`. The exact route can follow existing project conventions, but it must not replace `/register`, the course applicant form.

Signup flow:

1. Collect name if required by the product, email, password, and password confirmation. Validate on client for usability and on server as the authority.
2. Normalize email consistently, validate password policy, rate-limit signup and OTP requests, and create an unverified account or pending registration.
3. Send a short-lived, single-use email OTP using the configured transactional provider.
4. Verify the OTP before marking the account's email verified and enabling a session.
5. Provide resend with a cooldown, clear expiry feedback, and a safe way to change the submitted email.
6. Prevent duplicate active accounts and OTP replay. Return generic responses where account enumeration is possible.

Email OTP requirements:

- Generate using the selected maintained auth library's secure implementation.
- Store only a one-way hash of an OTP when the library allows/owns the storage design; never log or persist the raw OTP in application logs.
- Expire quickly (recommended default: 10 minutes), allow one successful use, limit attempts, and rate-limit sending by IP and normalized address.
- Use a cryptographically secure random source; do not use `Math.random`.
- Send emails with a clear Solfix sender, purpose, expiry, and “if you did not request this, ignore it” wording. Never include a password or session secret in email.
- Use a fake/mock mail provider in automated tests; never send test OTPs to real recipients.

An unverified account cannot access protected account features. Email verification is not a second factor and must not be described as MFA.

## 5. Administrator onboarding and mandatory MFA

### First administrator

- Bootstrap the first administrator through an explicit, one-time server/CLI command using environment-provided initial identity or another documented secure setup mechanism.
- Do not include a default password in source code or permit unauthenticated first-admin creation on a public route.
- Make initial admin setup idempotent and safe to rerun: it must not reset an existing admin password or MFA state unexpectedly.
- Require verified email and mandatory TOTP enrollment before granting dashboard access.

### Additional administrators

- An active admin with appropriate authority can invite another admin to a specific email address.
- Invitations are high-entropy, single-use, expire, and are stored hashed; they do not grant dashboard access by themselves.
- The invitee completes invite verification/email OTP, sets a password, verifies email, and enrolls TOTP by scanning a QR code or entering a manual secret.
- Require a valid authenticator code to confirm enrollment before marking MFA active.
- Generate recovery backup codes at enrollment and show them once with an explicit instruction to save them securely.
- Do not permit a second admin to invite or change roles unless the current authorization policy explicitly allows it. Enforce invitations and roles on the server.

### Admin sign-in and second factor

Admin login uses:

1. Email and password.
2. Mandatory TOTP authenticator code after valid primary credentials.
3. A one-use backup code instead of TOTP only as a recovery alternative.

Do not grant dashboard access after password verification alone. Do not treat the email OTP used for onboarding as a substitute for the admin's TOTP second factor. If an additional email OTP challenge is introduced for a documented threat model, keep it as an additional verified step and never weaken TOTP/backup-code requirements.

MFA secrets must be protected at rest using the auth library's supported encryption mechanism or a server-only encryption key. Recovery codes must be high entropy, one-time, and stored as hashes. Never return TOTP secrets or unused backup codes after enrollment.

## 6. Password lifecycle and recovery

### Forgot password

Provide separate user and admin flows, each with safe, understandable copy:

1. Ask for the account email.
2. Always return a generic confirmation that does not reveal whether the account exists.
3. Send a single-use, short-lived reset link or email OTP to the address on file.
4. Validate expiry, single use, rate limits, and password policy server-side.
5. On successful reset, invalidate reset artifacts and revoke existing sessions according to policy.
6. For administrators, password reset must not disable MFA or issue a dashboard session. A reset does not bypass the TOTP requirement on the next login.

Do not send reset passwords by email. Never include secrets in logs or analytics.

### Change password

Provide a protected account settings flow. Require the current password and a valid authenticated session; for admins, require a recent MFA verification/step-up challenge. Validate the new password and confirmation, rotate relevant session state, and offer to revoke other active sessions. Show success only after the password change is persisted.

### MFA recovery with backup codes

- At enrollment, generate a set of one-time recovery codes and display them once. Require an acknowledgement before finishing enrollment.
- Allow one unused backup code in place of a TOTP code during sign-in or recovery.
- Atomically consume the code so concurrent requests cannot reuse it.
- Never display the original codes again. Permit an authenticated admin to rotate the set after re-verifying password and TOTP; invalidate all previous codes.
- A successful backup-code login should prompt the administrator to regenerate remaining codes and re-enroll/replace the lost authenticator where necessary.
- Do not make email-only password reset a path around MFA.
- If all factors and backup codes are lost, provide a documented owner-operated recovery procedure (for example a secure CLI procedure with audited MFA reset). Do not provide a public “disable MFA” endpoint or unauthenticated support bypass.

## 7. Sessions, cookies, and authorization

- Use Better Auth's supported database-backed session implementation with Neon/PostgreSQL. Follow its current documented session and MFA APIs.
- Set auth cookies `HttpOnly`, `Secure` in production, `SameSite=Lax` or stricter where compatible, path-restricted, and bounded in lifetime.
- Preserve the existing 24-hour maximum session lifetime unless the product owner approves a different policy. Require completed MFA before establishing a fully authorized admin session.
- Rotate session identifiers after login, password changes, MFA enrollment/recovery, and privilege changes where supported.
- Revoke the current session on logout; revoke all sessions after password recovery and sensitive account compromise. Provide “log out other sessions” if supported.
- Validate the current session, account active status, role, and completed MFA on every protected server operation. Do not trust React state, route secrecy, a client-supplied role, or an unverified cookie.
- Do not store auth tokens in localStorage/sessionStorage. Consent preferences, analytics, and authentication sessions must be separate.
- Protect state-changing operations against CSRF using the selected auth library's mechanisms and validate request origin where appropriate.
- Rate-limit login, OTP verify/resend, password reset, invitation, TOTP challenge, and backup-code attempts. Avoid account enumeration and credential stuffing; use generic auth failure responses and progressive throttling.

## 8. Suggested environment configuration

Add placeholder names to `.env.example`, never actual credentials:

```dotenv
ADMIN_AUTH_PATH=solfix-admin-login
ADMIN_BOOTSTRAP_EMAIL=
ADMIN_BOOTSTRAP_USERNAME=
ADMIN_BOOTSTRAP_PASSWORD=
BETTER_AUTH_SECRET=
EMAIL_PROVIDER_API_KEY=
EMAIL_FROM=
EMAIL_OTP_TTL_SECONDS=600
AUTH_RATE_LIMIT_WINDOW_SECONDS=
AUTH_RATE_LIMIT_MAX_ATTEMPTS=
```

Use only variables the selected implementation needs. Read `ADMIN_AUTH_PATH` server-side at runtime, validate it at startup, and document that changing it requires updating the deployment environment and restarting/redeploying the app. Do not expose the bootstrap password after provisioning, and do not leave it as a long-lived reusable credential.

Prefer a transactional email service such as Resend for OTP, invitation, and password-reset delivery. Keep its API key server-only. Add verified sender/domain setup instructions and a local development mail sink or mock.

## 9. Database and audit records

Use the authentication library's documented Drizzle schema/migrations for accounts, verifications, sessions, and MFA. Add only necessary app-specific tables, such as admin invitations, hashed backup codes, rate-limit counters, or security audit events.

Database invariants:

- Unique normalized email; explicit account roles and active/verified/MFA states.
- OTP/reset/invite artifacts expire and are single-use.
- Backup codes are unique per account and atomically consumed.
- Admin role creation and MFA state changes are server-enforced.
- Keep secrets encrypted or hashed as appropriate; never store raw OTPs, raw recovery codes, or plaintext passwords.
- Record minimal security audit events for admin invitation, MFA enrollment/reset, credential changes, recovery, and session revocation. Do not store passwords, OTP values, full session cookies, or backup codes in audit events.

Create versioned migrations and test them against an isolated non-production database. Do not run destructive migrations against production automatically at app startup.

## 10. Email and UX requirements

Create clear, branded email templates for:

- Email verification OTP.
- Admin invitation.
- Password reset.
- Optional security notification after password/MFA changes.

Keep email content concise, accessible, and free from secrets. Include purpose and expiry, avoid revealing whether unrelated accounts exist, and use safe links with the expected host. Validate the configured public application origin; never construct reset/invitation links from an untrusted request Host header.

Each screen needs loading, validation, expired-code, rate-limited, resend-cooldown, server-error, and success states. Provide links for “Forgot password?”, “Back to sign in”, “Resend code”, and “Use a backup code” only where appropriate. Do not display sensitive account details in an error state.

Preserve the two-panel Solfix auth layout across the flow: left-side Solfix information/brand, right-side active form. The responsive layout must work on mobile, and the form must stay usable without JavaScript where practical or fail accessibly with a clear message.

## 11. Security tests and acceptance checklist

Add focused unit/integration tests. Use fake email delivery, isolated test credentials, and a non-production database. The work is complete only when:

### Configurable admin path

- [ ] Admin auth is accessible at the configured `ADMIN_AUTH_PATH`.
- [ ] Invalid/missing/reserved values fail safely; no conventional login route is silently exposed.
- [ ] Changing the environment value and restarting/redeploying moves the auth entry route without source edits.
- [ ] Old route returns not found after change; route is not placed in public nav, sitemap, or client-exposed config.
- [ ] Guessing or directly requesting admin dashboard/actions without a valid admin session and completed MFA is denied.
- [ ] Documentation explicitly states that a hidden path is not a security control.

### General and admin registration

- [ ] Public user registration verifies email with a short-lived, single-use OTP before enabling the account.
- [ ] Course applications remain separate and continue to work without an account.
- [ ] No public admin self-registration exists.
- [ ] Initial admin bootstrap is one-time/controlled; additional admins require an authorized invitation.
- [ ] Every admin completes verified-email onboarding and TOTP enrollment before dashboard access.

### MFA and account recovery

- [ ] Admin login requires password plus TOTP; valid one-use backup code is the only alternate second factor.
- [ ] Backup codes are displayed once, hashed at rest, atomically consumed, and cannot be reused.
- [ ] Forgot-password responses do not reveal account existence; reset artifacts expire and are single-use.
- [ ] Password reset does not disable MFA or grant an admin session.
- [ ] Change-password requires current credentials and admin step-up MFA; session revocation behavior is tested.
- [ ] Loss of all MFA factors has only a documented operator-controlled recovery path.

### Sessions and abuse protection

- [ ] Auth sessions are server-validated, database-backed, HttpOnly, production-secure, expiring, rotated, and revocable.
- [ ] Logout and password/MFA recovery revoke the intended sessions.
- [ ] Login/OTP/reset/invitation/MFA attempts are rate-limited without exposing user existence.
- [ ] OTPs, passwords, session identifiers, and backup codes do not appear in client bundles, logs, emails, or analytics.

### UX and engineering

- [ ] Login, signup, OTP, MFA enrollment/challenge, forgot/reset password, change password, and backup recovery use the two-panel Solfix auth layout.
- [ ] Forms are responsive, keyboard accessible, labeled, and provide clear loading/error/success states.
- [ ] Lint, TypeScript, focused tests, migrations, and production build pass.
- [ ] `.env.example`, email setup, admin bootstrap, route rotation, and MFA recovery are documented.

In the handoff, list the configured route variable and rotation procedure, email provider requirements, OTP expiry/rate limits, MFA/recovery behavior, migrations, tests run, and any deployment secrets or legal/product decisions still needed. Do not print secret values.
