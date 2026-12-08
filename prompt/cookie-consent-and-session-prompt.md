# Implementation Prompt: Cookie Consent, Analytics Preferences, and Sessions

Implement cookie consent and session behavior for Solfix as part of the Next.js App Router migration. Read [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md) for the target stack and [`frontend-content-preservation-prompt.md`](./frontend-content-preservation-prompt.md) for the existing UI/content. This prompt adds a consent experience; it does not replace the site's existing pages or branding.

## Objective

Add a clear cookie banner to the public landing experience with three explicit choices:

- **Accept** — enable optional Analytics cookies/measurement.
- **Deny** — keep optional Analytics disabled.
- **Modify cookie preferences** — open a preference dialog where the visitor can make a granular choice and save it.

Necessary cookies, especially the administrator's authentication/session cookie, remain available when required for the requested service. Never make analytics consent a condition of browsing, registration, or administrator authentication.

## Consent categories and defaults

Implement exactly these categories:

1. **Necessary** — always enabled and not switchable. This can include the consent-preference cookie itself, security/CSRF cookies required by the app, and the authenticated administrator's session cookie when an administrator signs in.
2. **Analytics** — optional and disabled until the visitor explicitly opts in.

Initial state is **no choice recorded**, not accepted. Do not initialize analytics scripts, cookies, pixels, SDKs, or analytics network requests before explicit Analytics consent. The banner must explain that Analytics helps Solfix understand site usage and improve the website, without implying that analytics data is collected if no provider is configured.

No analytics vendor or identifier is specified by the current project. Keep the consent mechanism provider-neutral. If an analytics provider is configured in a later step, load it only after opt-in. If none is configured, do not add a tracking provider merely to make the banner appear functional.

## Banner behavior and content

Show the banner on the public landing page for a visitor who has not yet saved a consent choice. Keep the preference state across public routes and reloads. A visitor can later reopen settings using a **Cookie settings** link in the site footer. The banner must not cover critical content or mobile navigation, and must remain usable on narrow screens.

Use the Solfix design language: clear readable text, black/white/gray surfaces, restrained brand red, visible focus, and buttons with comparable prominence. Do not use a preselected toggle, prechecked Analytics, hidden rejection controls, or dark patterns.

Recommended banner copy:

- Heading: **Your privacy choices**
- Body: **We use necessary cookies to keep this website working. With your permission, we also use Analytics cookies to understand how visitors use Solfix and improve the website. You can accept, deny, or change your preferences at any time.**
- Button labels, verbatim: **Accept**, **Deny**, **Modify cookie preferences**

If existing legal/privacy pages are absent, do not invent a policy URL. Provide a clearly identified placeholder destination only if the product owner approves it; otherwise omit a nonfunctional privacy-policy link.

### Button semantics

- **Accept** saves Necessary enabled and Analytics enabled.
- **Deny** saves Necessary enabled and Analytics disabled.
- **Modify cookie preferences** opens a dialog or accessible panel; it does not save consent by itself.
- The preference panel displays Necessary as enabled and locked, Analytics as an off-by-default toggle, and concise descriptions for both.
- Provide **Save preferences** and a way to close/cancel. Closing without saving must not create consent or silently change the previous saved preference.
- After a saved choice, hide the banner. Reopening **Cookie settings** must show the saved Analytics choice and allow it to be changed.

Keep Accept and Deny equally easy to find and use. Do not treat closing the banner, navigating away, or continuing to browse as consent.

## Preference persistence and versioning

Persist only the minimum consent record needed, in a first-party cookie readable by the server so the initial page can render consistently without a hydration flash. The record should include:

- Consent schema/version.
- Analytics choice (`true` or `false`).
- Choice timestamp.
- Expiry/renewal information appropriate to the approved retention policy.

Necessary remains implicitly enabled; do not present it as an optional choice. Do not store sensitive identifiers, applicant details, admin information, or raw analytics events in the consent record. Do not require an account or database row to remember anonymous preferences.

Use a secure cookie configuration appropriate to the selected implementation: `Path=/`, `SameSite=Lax`, `Secure` in production, a bounded `Max-Age`/expiry, and an intentional `HttpOnly` choice. Prefer server-side writes through a Server Action or Route Handler and validate submitted consent values. The preference is not an authorization credential; never use it to grant access.

Choose a consent lifetime only after checking the deployment's privacy requirements. Use a documented configurable default (for example, six months) if no product policy exists; do not describe the implementation as legal advice or claim compliance with every jurisdiction. When the consent schema changes materially, treat old records as needing renewed consent and show the banner again.

## Analytics gating

- Default to denied until explicit opt-in.
- Load analytics only after `analytics: true` is read from the validated consent cookie.
- Do not load analytics from `beforeInteractive`, root layout, unconditional HTML tags, or a global client effect that runs before consent is known.
- Do not send page-view events, identify visitors, create analytics identifiers, or prefetch tracking scripts before opt-in.
- When a visitor changes from accepted to denied, stop future analytics events and remove provider-owned optional cookies where supported. Explain any provider limitation; do not promise removal that cannot be performed.
- Ensure preference save and route navigation do not cause duplicate analytics initialization or duplicate page-view events.
- If no provider is configured, all analytics remains inactive regardless of a saved preference. Do not add a third-party analytics script or external request without an explicit configured provider and documentation.
- Do not enable analytics on `/admin/login` or `/admin/dashboard` by default. If a future business decision requires admin analytics, obtain explicit approval and avoid collecting applicant or administrator form contents.

## Authentication/session cookies

Consent preferences and authentication sessions are separate concerns. Implement session cookies according to the authentication library selected in the Next.js migration:

- Keep Better Auth's supported database-backed session behavior, using Neon/PostgreSQL as the session store.
- Use the library's documented secure cookie configuration: `HttpOnly`, `Secure` in production, appropriate `SameSite`, restricted path/domain, and bounded expiry.
- Preserve the current backend's 24-hour session lifetime unless the product owner explicitly approves a change.
- Create/rotate a session on successful login; validate it on every protected server operation; revoke it on logout; expire/reject stale sessions.
- Do not put an authentication token in localStorage, expose session secrets to client components, or reuse the consent cookie as a session.
- The admin session cookie is necessary for the administrator-requested authenticated service. Its operation must not depend on Analytics consent.
- Describe the necessary session cookie accurately in the preference panel; do not imply that administrators are being tracked by it.

Consent must not suppress, clear, shorten, or invalidate the authentication session. Denying Analytics must not sign an administrator out.

## Next.js implementation guidance

- Render the initial banner from server-known consent state where possible to avoid a visible flash or inconsistent hydration.
- Keep consent validation and cookie writes in server-only code. Use a small client component only for button interactions and the preference dialog.
- Revalidate or refresh the rendered state after a successful Server Action so analytics can only initialize after the saved cookie is present.
- Keep any analytics loader isolated behind a server-verified consent check. Never expose private keys or secret provider credentials to the browser.
- Add the **Cookie settings** action to the existing public footer without removing current footer links or contact information.
- Ensure the banner does not appear over the admin dashboard unless specifically approved; the public footer settings entry is for public-site preferences.
- Keep consent UI usable with keyboard and assistive technology: semantic dialog, descriptive labels, correct toggle state, focus management, Escape/cancel behavior that does not save, and focus returned to the opener.
- Respect reduced-motion preferences and avoid blocking registration or navigation while consent controls are visible.

## Security, privacy, and error handling

- Validate server submissions against a strict schema; accept only the defined category keys and boolean values.
- Do not trust a client-provided consent record as evidence of administrator identity or permissions.
- Do not log full cookie values, session IDs, consent tokens, or analytics payloads.
- Use the smallest possible consent cookie and avoid personal data in it.
- If preference persistence fails, surface an understandable error and do not claim the choice was saved. Keep analytics disabled when consent state cannot be verified.
- Do not swallow cookie-write, authentication, or analytics-initialization errors silently.
- Document which cookies are necessary, what Analytics means, the retention period, and how to reopen/change preferences. If legal text is required, ask the product owner/legal reviewer to supply or approve it.

## Focused tests and acceptance criteria

Add tests for the behavior introduced here. The implementation is complete only when:

- [ ] A first-time public visitor sees the banner with **Accept**, **Deny**, and **Modify cookie preferences**.
- [ ] A first-time visitor sends no analytics script request, analytics cookie, pixel, or analytics event before opting in.
- [ ] Accept saves Analytics enabled and activates a configured provider only after the save succeeds.
- [ ] Deny saves Analytics disabled and leaves optional tracking inactive.
- [ ] Modify opens a preference interface with Necessary locked on and Analytics off by default for a new visitor.
- [ ] Saving custom preferences persists the selected value; closing/canceling without saving does not grant consent.
- [ ] A saved choice survives reloads and navigation without a banner flash; **Cookie settings** can reopen and change it.
- [ ] A material consent-version change prompts for renewed choice.
- [ ] Denying or withdrawing Analytics consent does not break the public site, registration, or authenticated administrator session.
- [ ] Authentication cookies are separate, server-validated, HttpOnly, production-secure, expiring, and revocable on logout.
- [ ] Consent controls work on mobile, with keyboard, screen readers, focus management, and visible focus.
- [ ] Errors saving preferences are surfaced; analytics stays disabled when saved consent cannot be confirmed.
- [ ] No unconfigured third-party analytics provider is added.
- [ ] Tests, lint, type-check, and production build pass; setup/privacy documentation accurately reflects the final behavior.

In the handoff, state the chosen consent retention period, cookie names/categories, the analytics provider (or explicitly “none configured”), tests run, and any privacy-policy/legal decision still requiring owner review.
