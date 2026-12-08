# Implementation Prompt: Catch, Classify, and Clearly Present Application Errors

Implement a consistent error-handling system for the Solfix Next.js application. Follow the target architecture in [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md), secure auth rules in [`secure-auth-and-admin-route-prompt.md`](./secure-auth-and-admin-route-prompt.md), and the service request flow in [`service-request-and-admin-management-prompt.md`](./service-request-and-admin-management-prompt.md).

The goal is to catch failures at the right boundary, show the user a relevant and actionable message, preserve safe input when possible, and log enough redacted context for maintainers. Do not hide failures, leak server internals, or display a success state when an operation failed.

## 1. Error-handling principles

- Validate at the server boundary; client validation is for quick feedback, not a security guarantee.
- Use typed success/error results for expected form and business-rule failures.
- Let unexpected failures reach the correct Next.js error boundary after safe logging.
- Map known failures to clear, actionable user messages.
- Never show stack traces, SQL errors, provider credentials, raw database errors, session tokens, OTPs, MFA secrets, signed URLs, or internal infrastructure detail to users.
- Do not catch an error and return an empty list, default record, or success-shaped response that hides the failure.
- Do not broadly catch errors unless the code either handles the case meaningfully or rethrows it.
- Preserve non-secret form values on retry where safe; never repopulate passwords, OTPs, reset codes, or backup codes after failure.
- Provide a retry action only when retrying is safe. Avoid automatic retries for non-idempotent creates or mutations unless an idempotency strategy prevents duplicates.

## 2. Error classes and user presentation

Define a small, centralized set of safe error categories, such as:

- **Validation** — identify the field and tell the visitor what to correct.
- **Unauthenticated/session expired** — explain that the user needs to sign in again; preserve no auth secrets.
- **Unauthorized** — show a generic access-denied state without revealing protected resource existence.
- **Not found** — show a useful not-found page for public routes and a neutral message for private resources.
- **Conflict/duplicate** — explain the corrective next step without disclosing whether another account exists where that would enable enumeration.
- **Rate limited** — ask the user to wait and retry; include a countdown only if based on a real server retry period.
- **Network/unavailable** — say the service could not be reached and offer a retry when safe.
- **Storage/upload** — explain file type/size or temporary upload failure without exposing S3 internals.
- **Unexpected server error** — display a calm generic message and a short reference ID for support.

Prefer inline field feedback for validation, a page-level alert for submission/API failure, and a concise toast/status announcement for non-blocking operations. Do not show multiple duplicate alerts for the same failure.

Use accessible markup (`role="alert"` for urgent errors, `role="status"` for non-urgent updates, `aria-describedby` for field errors, focus management for route-level failures). Make messages readable on mobile and compatible with the Solfix visual system.

## 3. Next.js error boundaries and route states

Implement the appropriate App Router files:

- `error.tsx` for recoverable route-segment rendering failures, with a meaningful retry action using the supported Next.js reset mechanism.
- `global-error.tsx` for root-level unexpected rendering failures, including the required document structure and a minimal usable recovery UI.
- `not-found.tsx` for missing public routes and resources.
- Loading UI for routes/data that genuinely suspend or take time; avoid a global full-screen blocker for already available server-rendered content.

Error boundary components must not reveal server exceptions. Keep a safe generic message, a retry/home action where appropriate, and a support reference ID if the server provided one. Do not make a retry button that endlessly repeats a permanent authorization or validation failure.

## 4. Forms, server actions, and API responses

For registration, service requests, admin sign-in, email OTP, MFA, password reset/change, account settings, and applicant/request management:

- Return a predictable, typed result that distinguishes field errors from general errors.
- Validate all inputs with the central schema on the server and return only safe field/message pairs.
- Preserve safe values after validation or transient network failures.
- Disable only the submitting action while pending; retain access to other navigation where appropriate.
- Prevent double submission for create/mutation operations.
- On success, show success only after the operation is confirmed durable.
- On failure, keep the user on the relevant page with a useful action (correct field, resend, sign in, retry, or contact support).
- Handle expired email OTP, expired session, invalid MFA code, used backup code, expired reset token, invalid invitation, and rate-limit states distinctly enough to guide the user.
- Return stable error codes for client mapping, not raw database/auth provider messages.

For server actions, use the installed Next.js/Auth library's current supported patterns. Do not turn unexpected exceptions into a generic resolved promise that the UI interprets as success.

## 5. Authentication and authorization failures

- An expired or invalid session must be cleared/revoked using the auth library's supported mechanisms and send the user to the configured sign-in route.
- Preserve the configurable `ADMIN_AUTH_PATH`; never redirect to or expose a hard-coded default admin login path.
- Distinguish sign-in failure from access-denied behavior without confirming whether an email/account exists.
- Missing MFA, incomplete admin onboarding, inactive admin, and insufficient role must not render protected data.
- Unauthorized requests return correct server status and a safe message; hiding a button is not authorization.
- Never display whether a private applicant/service request exists to an unauthorized visitor.
- If an admin action partially succeeds (for example database deletion succeeded but S3 cleanup failed), state exactly what completed and what needs retry; do not imply all operations completed.

## 6. Logging, diagnostics, and reference IDs

- Generate a non-sensitive correlation/request ID for server errors and include it in the safe user message where useful.
- Log the request ID, error category, route/operation, and sanitized technical context.
- Redact personal names, emails, phone numbers, request content, applicant details, authentication headers, cookies, passwords, OTPs, backup codes, signed URLs, and secret environment values.
- Keep detailed stack traces and provider errors server-side and only in a controlled environment. Do not return them in production responses.
- Use the project's configured monitoring/logger if one exists. If none exists, create a small server-only logging interface rather than adding multiple monitoring packages.
- Do not log expected field validation errors as server failures.
- Ensure logging failure does not turn an otherwise handled response into a success-shaped result or leak more data.

## 7. Recovery and safe retry behavior

- Retry read-only/transient operations only when appropriate, with bounded attempts and backoff.
- Do not automatically retry applicant creation, service-request creation, password changes, OTP verification, invitation acceptance, or deletion unless the operation is idempotent and duplicate-safe.
- For an ambiguous network outcome after a mutation, explain that the result could not be confirmed and provide a safe refresh/status-check path.
- Do not erase valid form data after an unrelated server error.
- Make file-upload errors explain allowed types/limits and allow the user to select another file.
- Avoid unbounded retry loops and silent fallback values.

## 8. Tests

Add focused tests for:

- Field-level validation mapping and accessible message rendering.
- Network/server failure versus confirmed success states.
- Duplicate-submit prevention and safe retry behavior.
- Session expiry, unauthorized access, and configured sign-in redirects.
- OTP/MFA/reset/invitation failure messages without account enumeration.
- Generic production errors that omit stack traces, SQL/provider internals, and secrets.
- Correlation ID generation and log redaction of PII, tokens, cookies, and phone numbers.
- Error-boundary retry and not-found behavior.
- Partial failure behavior for database/S3 operations.

## 9. Acceptance criteria

- [ ] Expected user-correctable failures identify the next action.
- [ ] Unexpected errors are trapped at an appropriate boundary and provide a recovery path.
- [ ] No server stack trace, raw database/provider error, auth secret, or sensitive customer data reaches the browser.
- [ ] All mutations show success only after confirmed completion.
- [ ] Safe fields remain available for retry; passwords/OTP/MFA secrets do not.
- [ ] Session expiry and authorization errors preserve the configurable admin login route and never expose protected data.
- [ ] Logging is useful, correlated, and redacted.
- [ ] Errors are accessible to keyboard and screen-reader users.
- [ ] Tests, lint, type-check, and production build pass.

In the handoff, summarize the error categories, user-facing behavior, logging/redaction choices, tests run, and any failure path that still requires external provider configuration.
