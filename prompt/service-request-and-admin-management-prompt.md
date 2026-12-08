# Implementation Prompt: Public Service Requests and Admin Follow-up

Add a customer service-request feature to Solfix using the Next.js, Neon/PostgreSQL, Drizzle, Better Auth, and private-storage architecture in [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md).

Assumption for this prompt: a service request is a customer inquiry about electronics/device repair or another Solfix service, separate from the existing course application form. Keep `/register` for course registration. If the repository contains an approved service catalog, use it; otherwise make categories easy for the owner to edit and do not invent specific service guarantees.

The feature must let a visitor explain what they need, provide a budget range and working contact details, choose how they prefer Solfix to respond, and let an authorized administrator review and follow up by phone or WhatsApp.

## 1. Public request entry

Add a clear **Request a Service** action to the public site and a dedicated route such as `/service-request`. Keep it distinct from course enrollment and public account signup. Ensure it works from the homepage, navigation, and footer without disrupting existing section links.

Use the established Solfix visual language and responsive form layout. Include:

- Page heading: **Request a Service**
- Introductory copy: **Tell us what you need help with, your budget, and how you would like us to contact you. Our team will review your request and follow up.**
- Back-to-home navigation.
- Accessible field labels, required-field indicators, field-level errors, pending state, clear success state, and a visible retry path if submission fails.

Do not promise a response time unless the business owner provides one. Do not claim that submitting a request guarantees a quote, repair, appointment, or service availability.

## 2. Request form

Create a server-validated form with at least:

| Field | Required | Notes |
|---|---:|---|
| Full name | Yes | Requester's name |
| Email address | No | Optional fallback contact; validate if supplied |
| Contact phone | Yes | Phone number the administrator can call |
| Service/device category | Yes | Use the real approved catalog if present; otherwise start with editable choices such as Laptop, MacBook, Mobile phone, Other |
| Request summary | Yes | Short description/title of what is needed |
| Request details | Yes | Free-text description of the issue/service and relevant context |
| Budget range | Yes | Select one budget option; do not make a quote or price promise |
| Preferred response method | Yes | Phone call, WhatsApp, or Either is fine |
| WhatsApp number | Conditional | Show when WhatsApp is selected or allowed; default to the contact phone only after explicit user confirmation, and allow a different number |
| WhatsApp availability confirmation | Conditional | When using WhatsApp, ask the requester to confirm that the supplied number is reachable on WhatsApp |

Use a radio group or select for a single preferred response method; do not use independent checkboxes that allow contradictory choices. Clearly explain that “Either is fine” permits either channel.

### Budget options

Use a real select/radio control with a “Choose a budget” initial value, not a free-form unbounded number. Since the business has not supplied official service price bands, keep the choices in one typed configuration/schema and make them easy to edit. Suggested initial RWF bands, subject to owner approval before launch:

- Under 50,000 RWF
- 50,000–150,000 RWF
- 150,001–300,000 RWF
- Above 300,000 RWF
- Not sure — please advise

Do not present these bands as Solfix prices or guaranteed quote ranges. If the owner has not approved numeric bands, use non-numeric options such as **Low**, **Medium**, **High**, and **Not sure — please advise**, or hold launch of the numeric selector until approval. Keep the currency visible so users understand the scale.

### Phone and WhatsApp handling

- Normalize phone numbers on the server to a consistent international representation appropriate for Rwanda; reject invalid numbers with a clear message.
- Do not silently assume that a normal call number is WhatsApp-enabled. If the requester chooses WhatsApp, show the WhatsApp number field and confirmation control.
- If “Use my contact phone for WhatsApp” is offered, it must be an explicit opt-in, not a preselected assumption.
- Validate the preferred method and all conditional fields server-side; reject WhatsApp selection if required WhatsApp details/confirmation are absent.
- Do not expose phone numbers in public pages, URLs, analytics, or unprotected API responses.

## 3. Submission, persistence, and privacy

Create a `service_requests` PostgreSQL table using Drizzle migrations. Store at least:

- UUID request ID.
- Requester name and optional email.
- Normalized callback phone and optional normalized WhatsApp number.
- Preferred contact method and WhatsApp confirmation state.
- Service/device category, summary, full details, and selected budget range.
- Status, internal admin notes, and timestamps.
- Admin contact tracking fields such as `lastContactedAt` and `lastContactMethod`, when an administrator records an attempt.

Use a constrained status set, for example `new`, `reviewing`, `quoted`, `contacted`, `in_progress`, `completed`, and `declined`; ensure the dashboard and database schema use the same values. Do not imply that changing a status sends a quote or message.

On public submission:

- Validate with a strict server-side Zod schema and normalize values.
- Ignore or reject client-supplied ID, status, timestamps, role, and admin-note fields.
- Apply sensible field length limits and rate limiting; add a honeypot or equivalent low-friction spam control if appropriate.
- Save the request before showing success. If persistence fails, show an error and do not return a success-shaped response.
- Avoid logging full request details, phone numbers, or email addresses.
- Do not require an account for submitting a service inquiry.
- Do not collect file attachments unless specifically requested and the private S3 upload safeguards from the main migration prompt are implemented.

Suggested success copy:

- Heading: **Request Received**
- Body: **Thank you for contacting Solfix. Your service request has been received. We will use your selected contact method to follow up.**
- Action: **Done**

Do not say that an email, call, or WhatsApp message has already been sent; submission alone only records the request.

## 4. Protected admin service-request page

Add a dedicated admin service-request view, for example `/admin/service-requests`, protected by the same server-side admin authorization and mandatory MFA rules as the existing dashboard.

The page must let an authorized admin:

- See a paginated, searchable list of requests.
- Filter by status, preferred response method, and date range.
- View who submitted the request, what they need, contact details, service category, budget range, chosen contact method, and submission/update times.
- Open a detail view without exposing details to public routes or shared caches.
- Update status from the approved status set.
- Add/edit private internal notes that are not visible to the requester.
- Record a contact attempt, method, and time; distinguish “contact attempt recorded” from “message sent” or “request completed.”
- Confirm before any deletion/archive operation if one is implemented.
- Refresh data and see clear loading, empty, error, and success states.

Use server-side pagination and bounded queries; do not load all customer requests into the browser. Ensure lists and exports never include passwords, sessions, MFA data, or unrelated applicant data.

## 5. Call and WhatsApp follow-up actions

For each request, show the admin's preferred action prominently:

- **Call** — link to `tel:<normalized phone>`.
- **Open WhatsApp** — link to `https://wa.me/<digits-only international phone>` with an optional short, URL-encoded draft message.
- If the requester chose “Either is fine,” show both actions.
- If a WhatsApp number was not supplied/confirmed, do not show an actionable WhatsApp link; explain which contact value is missing.

Use only a phone number stored for that specific request and normalized server-side. Do not construct links from arbitrary query parameters or unvalidated client input. The WhatsApp action should open the official WhatsApp handoff with a draft only; it must not send a message automatically or claim delivery.

Suggested neutral draft:

> Hello {requester name}, this is Solfix following up about your service request ({request summary}). Is now a convenient time to discuss it?

Encode the message safely. Keep the admin able to edit it before sending. Avoid putting the user's full request details, email, or sensitive information into the WhatsApp URL.

After opening a call/WhatsApp action, let the admin explicitly record that they attempted contact and choose the method. Do not automatically mark a request as successfully contacted just because an external link opened.

## 6. Existing admin dashboard integration

Add a clear **Service Requests** navigation entry to the existing protected admin workspace. Keep applicant registrations and service requests as separate data types and views; do not mix counts, status values, exports, or delete actions between them.

If adding a summary metric, label it clearly (for example **New Service Requests**) and make it query the service-request table. Do not change current applicant dashboard behavior unnecessarily.

## 7. Security and authorization

- All admin reads and mutations must validate the server-side session, admin role, active state, and completed MFA.
- Public callers may create a request only; they must never list, read, edit, or delete requests.
- Protect state-changing endpoints against CSRF using the selected auth framework's mechanisms and validate origin where appropriate.
- Validate request IDs and status values server-side; use parameterized Drizzle queries.
- Protect PII with no-store/private response caching and redact sensitive fields from logs.
- Apply rate limits and abuse protection to public submissions; avoid user/account enumeration.
- Keep admin notes and contact logs private and escape user-supplied text in rendered UI.
- Do not store phone numbers or full request details in browser localStorage or analytics.
- Apply the site's cookie-consent rules: optional analytics must not collect service-request contents or contact details, and no tracking should run before consent.

## 8. Accessibility and content handling

- Use semantic labels and fieldsets for preferred contact choices.
- Announce validation and submit results accessibly.
- Make conditional WhatsApp inputs understandable to screen readers and update them without losing focus.
- Ensure tel/WhatsApp buttons have descriptive accessible names and work on mobile.
- Keep all content and contact actions keyboard accessible with visible focus.
- Preserve the selected budget, contact preference, and details after a recoverable submission failure.
- Do not use the contact details for marketing unless the requester separately opts into a clearly described marketing purpose. A service follow-up choice is not marketing consent.

## 9. Focused tests and completion criteria

Add tests covering:

- Valid service request creation and server-generated ID/status/timestamps.
- Missing/invalid fields, invalid phone normalization, invalid budget/status, and unknown fields.
- Conditional WhatsApp validation and explicit confirmation.
- Public users cannot read or mutate requests.
- Admin authorization and MFA are required for every request-management action.
- Search/filter/pagination do not cross-contaminate applicant records.
- `tel:` and WhatsApp links use only normalized stored numbers and safe encoded text.
- Opening an external follow-up link does not automatically mark a request contacted.
- Database failure produces an honest error, not a false success.
- Phone, email, and request details do not leak to public pages, analytics, or logs.

Before handoff, run the relevant formatter, lint, type-check, tests, Drizzle migration checks, and production build. Document any numeric budget bands that need owner approval. Report the routes, fields, status workflow, contact-action behavior, migrations, tests run, and any unverified infrastructure setup.
