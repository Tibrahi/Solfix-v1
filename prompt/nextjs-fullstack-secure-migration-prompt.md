# Implementation Prompt: Migrate Solfix to a Secure Next.js Full-Stack Application

> Use this prompt with a coding agent in the Solfix repository. It defines the desired implementation, product behavior, UI structure, security constraints, and acceptance criteria. Treat the repository's existing frontend and backend as the source of truth for current features and content; do not replace them with a generic template.

## Mission

Rebuild Solfix as one cohesive, production-ready full-stack web application using the Next.js App Router. Replace the separate Vite/React frontend and Express/Vercel-function backend with Next.js pages, server components, server actions or route handlers, and shared server-only services.

Use this target stack:

- Next.js App Router and TypeScript.
- Tailwind CSS using a supported local build-time setup, not the Tailwind CDN.
- Neon-hosted PostgreSQL as the system of record.
- Drizzle ORM and versioned SQL migrations for the schema and queries.
- S3-compatible private object storage for payment-proof images.
- Better Auth with its Drizzle/PostgreSQL integration for administrator credentials and database-backed sessions.
- Secure password hashing and server-enforced authorization on every admin operation.
- Zod (or an equivalent runtime schema validator) for every trusted server input.
- Google Fonts and Google Material Symbols Rounded for the typography/icon system.

Deliver a working implementation in the repository: application code, schema, migrations, setup documentation, environment template, and focused tests. Do not stop after producing a plan or scaffolding.

## 1. First inspect and plan from the existing repository

Before editing:

1. Read the current frontend and backend source, package manifests, deployment config, and the two implementation guides in `prompt/`.
2. Confirm all current routes, labels, form options, data fields, status values, API behavior, and assets.
3. Check the git worktree and preserve unrelated user changes.
4. Make a concise implementation checklist, then implement the migration end-to-end.

Use [`full-frontend.md`](./full-frontend.md) for the UI and interaction inventory and [`full-backend.md`](./full-backend.md) for the existing API, storage, and authentication behavior. If either guide differs from source, verify the source and follow the source.

Do not delete or overwrite old application code until the Next.js replacement builds and the required behavior is represented. Avoid unrelated redesign or product feature creep.

## 2. Target architecture

Build a single Next.js application with clear boundaries:

```text
app/
  (public)/
    page.tsx
    register/page.tsx
  admin/
    login/page.tsx
    dashboard/page.tsx
  api/                         Only where browser/server integration requires handlers
components/
  public/
  registration/
  admin/
  ui/
lib/
  auth/                        Server-only auth/session helpers
  db/                          Neon connection, Drizzle schema and queries
  storage/                     S3 signing and object operations
  validation/                  Shared Zod schemas
  rate-limit/                  Server-side throttling
drizzle/
  migrations/
```

This is a guiding organization, not a requirement to create empty folders. Keep related concerns cohesive and use the repository's conventions where appropriate.

Use React Server Components by default. Add `"use client"` only for components requiring browser state or event handlers (form interactions, menu toggles, dialogs, file previews, and dashboard filters). Keep database access, credentials, signing keys, password hashes, session operations, and admin authorization in server-only modules. Do not expose server secrets or privileged data through props, client bundles, logs, or `NEXT_PUBLIC_*` variables.

Use current stable, mutually compatible package versions. Avoid experimental Next.js APIs unless necessary and verified. Keep TypeScript strict and avoid `any`.

## 3. Preserve the existing product and visual hierarchy

Retain Solfix's content and core appearance: professional electronics-repair training, dark navigation/hero/footer, bright course-information sections, readable black/white/gray contrast, card-based content, restrained motion, and responsive layouts. Use Solfix's existing palette as the foundation; the HTML currently defines a red brand color `#DC2626` in addition to near-black and gray. Use red sparingly for emphasis and actionable states rather than recoloring every surface.

Keep the current information architecture and routes:

- `/` — public course-marketing homepage.
- `/register` — public course registration.
- `/admin/login` — administrator sign-in.
- `/admin/dashboard` — protected applicant management.

Unknown routes should use a deliberate not-found experience, not silently redirect every invalid path to the homepage. Preserve direct-link and refresh behavior for all routes.

### Public homepage composition, in order

1. **Sticky Navbar:** Solfix logo/wordmark; Home; Curriculum; Benefits; Register; admin Login when signed out; admin account menu when signed in. On mobile, use a real toggleable menu. Section links must work from both the homepage and other routes, with correct return-to-home anchor navigation.
2. **Hero:** “Electronic Devices Repair Training,” limited-seats badge, board-level repair training introduction, Register Now and View Curriculum actions, hands-on/certificate highlights, and repair image.
3. **Curriculum (`#curriculum`):** Four modules—Hardware Fundamentals, Power & Circuit Repair, Firmware & Software, Advanced Techniques—with three topic/description items each, imagery, plus real-world repair case studies.
4. **Complete Training Package:** Board Level Repair Masterclass, included laptop/MacBook/mobile/diagnostic/firmware/soldering topics, three-month intensive duration, hands-on format, certificate, lifetime support, and 250,000 RWF price. Enrollment actions go to registration.
5. **Benefits (`#benefits`):** Certificate, unlimited sit-ins, group support, professional mentors, hands-on diagnostics, and step-by-step guide.
6. **Free Bonuses:** Quick Reference Guide, Fault Finding Flowcharts, Tools & Equipment Guide, and Component Identification Guide.
7. **Payment Options:** MTN Mobile Money, Airtel Money, Bank of Kigali, and Equity Bank, plus the flexible-payment contact note.
8. **Footer:** Brand summary, social links, curriculum/benefits/register quick links, Kigali contact details, and dynamic current year.

Keep responsive behavior intentional: stacked layouts on small screens; side-by-side hero and course details on larger screens; card grids that scale by breakpoint; tables or data grids that remain usable on narrow screens. Do not rely on horizontal overflow as the only mobile strategy for admin actions.

### Visual system, typography, and icons

- Load **Inter** for body/UI text with `next/font/google` (or another supported optimized Google font integration). Use one complementary Google font, such as **Manrope**, for headings only if it improves the established visual style; keep font weights deliberate and limited.
- Use **Google Material Symbols Rounded** for interface icons. Prefer a local, build-reproducible integration when practical; otherwise load the official Google Fonts stylesheet once in the root layout. Use consistent icon sizing/weight and accessible text labels for icon-only buttons.
- Define reusable Tailwind theme tokens for Solfix colors, surface/background levels, borders, typography, radius, and focus states. Avoid repeating arbitrary values across pages.
- Use semantic headings, visible keyboard focus, sufficient contrast, reduced-motion-aware animation, meaningful image alt text, and accessible names for controls.
- Prefer local project assets or stable optimized image sources; use Next.js image handling where appropriate. Avoid shipping huge embedded logo data URLs or unbounded external images.

## 4. Registration experience

Rebuild the current registration form and retain these fields:

| Field | Key | Required | Values/behavior |
|---|---|---:|---|
| Full name | `fullName` | Yes | Text |
| Email address | `email` | Yes | Valid email |
| Facebook name | `facebookName` | No | Text |
| Present work | `presentWork` | No | Text |
| Present address | `presentAddress` | No | Text |
| Mobile number | `mobileNumber` | Yes | Rwanda phone entry |
| Desired course | `desiredCourse` | Yes | Board Level Repair Masterclass, current value `boardlevel`, price 250,000 RWF |
| Training format | `trainingFormat` | Yes | `fulltime`, `parttime`, or `weekend` |
| Payment mode | `paymentMode` | Yes | `mtn`, `airtel`, `bk`, or `equity` |
| Payment proof | `paymentProof` | No | PNG/JPEG image uploaded privately to S3 |
| Additional notes | `additionalNotes` | No | Textarea |

Preserve the current user journey: home/back link, explanatory header, grouped responsive form, field-level validation, pending submit state, clear error feedback, successful-registration confirmation, and a way to submit another application.

### Validation and upload requirements

- Define one server-side Zod schema as the source of truth; share only safe validation rules with the client.
- Validate and normalize all fields server-side; trim strings, bound lengths, reject malformed email/phone values, reject unknown course/format/payment values, and never trust client-supplied status, timestamps, IDs, or admin fields.
- Resolve the existing phone mismatch deliberately: the current validator expects exactly nine digits after stripping punctuation, while the placeholder/error example shows a ten-character local number. Make the visible example, max length, normalization, and server rule agree; document the selected Rwanda representation and do not leave contradictory copy.
- Use a sensible image size ceiling (default 5 MB), allow only PNG/JPEG, validate file metadata and content as far as the upload flow permits, and show understandable client errors.
- Keep S3 buckets private. Never expose AWS credentials or public object URLs. Use short-lived presigned upload/download operations, generated unpredictable object keys, strict content-type/size constraints, and server authorization for receipt retrieval.
- Do not place base64 image data in applicant JSON or PostgreSQL.
- Prevent orphaned uploads where practical: track upload intent/object key, associate it only with a valid registration, and clean up abandoned uploads with a safe lifecycle/cleanup strategy.
- Rate-limit public registration and upload-signing actions. Do not log full applicant submissions or payment-proof contents.

Registration should create an applicant record with status `pending` and server-generated timestamps. The success state must only appear after the PostgreSQL write succeeds. Clearly surface server errors; do not fake a successful result if the database or S3 operation failed.

## 5. Admin sign-in, session, and authorization

Replace localStorage bearer-token auth with secure, server-managed sessions:

- Use Better Auth with its Drizzle/PostgreSQL integration, email/password authentication, and database-backed sessions. Verify the current stable API for the installed version and follow its security guidance.
- Hash passwords with Argon2id or bcrypt using a suitable cost. Never store plaintext passwords or return password hashes.
- Set session cookies `HttpOnly`, `Secure` in production, `SameSite=Lax` (or stricter when compatible), path `/`, and an appropriate expiry. Rotate session on login; revoke it on logout; validate it on every protected server operation.
- Protect `/admin/dashboard` on the server, not just by hiding links or checking client state. Recheck authorization in every action/route handler that returns or mutates admin data.
- Implement login throttling, generic credential failure messages, input validation, and appropriate CSRF/origin protections for state-changing requests.
- Seed/bootstrap the initial admin using explicit environment configuration or a safe one-time command. Never ship a hard-coded default password or publicly callable default-admin initializer. Document the first-admin setup and credential rotation procedure.
- Keep login, logout, and expiry behavior consistent across server-rendered pages, forms, and API responses. No admin session token may be readable by browser JavaScript.

The navbar should render admin controls from server-verified session state. The “Profile Settings” behavior should be functional or removed; do not leave a menu item that merely points to the dashboard without opening settings.

## 6. Admin dashboard and operations

Retain the dark professional dashboard and the current workflows:

- Sticky header with Solfix Admin brand, authenticated username, settings, and logout.
- Four summary cards: total applicants, pending, approved, rejected.
- Search by name/email/phone and filter by pending/approved/rejected/all. Filters should have a clear apply/debounce behavior and should remain synchronized with the URL or server query state in a predictable way.
- Applicant table with name, email, phone, course, status, and actions; show useful empty, loading, and error states.
- Applicant detail dialog/page with all provided applicant fields, submission time, status, notes where applicable, and a protected payment-proof preview/download.
- Change status among pending/approved/rejected; validate allowed state values on the server.
- Confirm destructive deletion and remove associated payment-proof objects safely.
- Export the currently filtered dataset to Excel, keeping export behind admin authorization and avoiding accidental export of hidden internal fields or secrets.
- Credential settings for email/phone/username and password change with current-password verification and confirmation. Validate uniqueness and show clear success/failure states.
- Keep list refresh and statistics current after mutations. Use pagination or bounded server queries for scalable applicant lists rather than loading the full database into the browser.

If existing backend statistics include recent submissions and course distribution, retain them in the data layer; displaying them is a small optional dashboard enhancement, not a reason to remove the existing four primary metrics.

## 7. Neon PostgreSQL and Drizzle data model

Use Neon serverless PostgreSQL with Drizzle ORM. Create explicit schema and migrations for at least:

### `applicants`

- UUID primary key.
- Required full name, email, normalized mobile number.
- Optional Facebook name, present work, present address, course, training format, payment mode, and additional notes.
- Status constrained to `pending`, `approved`, or `rejected`, default `pending`.
- Optional private S3 object key and safe metadata for the payment proof; never persist raw image bytes/base64.
- Optional admin notes if the dashboard supports them.
- `submitted_at`, `updated_at` timestamps managed by the server.
- Indexes appropriate for status, submission order, email/phone lookup, and actual search strategy.

### Admin/auth tables

Use the auth library's required user/account/session schema or a carefully defined equivalent. Include unique normalized email and username where applicable, a password hash, role/active state, created/updated timestamps, and revocable expiring sessions. Do not create a permissive public user registration route: the product currently has administrator sign-in only.

Use SQL constraints and indexes in addition to application-level validation. Use parameterized query APIs. Add pagination and safe ordering allowlists. Do not interpolate user-provided search/sort input into raw SQL.

Create repeatable Drizzle migrations and scripts for `db:generate`, `db:migrate`, and safe admin bootstrap as appropriate. Never run destructive production migrations automatically at application startup.

### Existing Mongo data migration

Provide a one-time, idempotent importer or a clearly documented migration procedure for applicant records from the current MongoDB schema to PostgreSQL, including status, timestamps, optional fields, and receipt references where possible. Support dry-run/reporting. Do not invent Mongo credentials, run against production by assumption, or delete/alter old Mongo records during import. If legacy receipts are base64 data URLs, migrate them to private S3 objects only when the necessary source and S3 credentials are explicitly provided; otherwise report them as requiring a controlled migration.

## 8. S3 storage service

Implement a server-only storage module using the AWS SDK v3 (or a compatible S3 client):

- Read bucket, region/endpoint, and credentials from server-only environment variables.
- Use a private bucket with public access blocked and encryption enabled where supported.
- Generate random object keys; do not use user filenames as keys.
- Issue short-lived, narrowly scoped presigned uploads/downloads.
- Restrict upload size and MIME type; verify association with an applicant before showing a receipt.
- Return only short-lived signed URLs after server-side admin authorization.
- Delete the receipt object when its applicant is deleted, with explicit handling/logging if database deletion succeeds but object deletion fails.
- Avoid logging signed URLs, credentials, image content, or unnecessary personal data.

Document an S3-compatible configuration path so an AWS S3 bucket or compatible provider can be used without changing application business logic.

## 9. Server actions, route handlers, and error design

- Use server actions for same-origin form mutations where they simplify secure Next.js integration; use route handlers for browser upload signing, health checks, and any API contract genuinely needed.
- Validate input at the boundary, enforce authentication/authorization on the server, and return typed success/error results.
- Use explicit status codes and useful user-facing errors. Do not swallow database, auth, or storage errors or return success-shaped fallbacks.
- Keep private database and storage access out of client components. Avoid importing server modules into client bundles.
- Add security headers (including a considered Content Security Policy), safe cache directives for admin/PII pages, and structured server logs with secrets and sensitive payloads redacted.
- Add a health endpoint that reports application availability and database connectivity without disclosing connection strings or internal infrastructure detail.
- Make database connections compatible with Neon/serverless runtime; do not open a new unbounded connection for every request.

## 10. Environment and deployment

Provide `.env.example` with placeholder names only, for example:

```dotenv
DATABASE_URL=
BETTER_AUTH_SECRET=
ADMIN_EMAIL=
ADMIN_USERNAME=
ADMIN_INITIAL_PASSWORD=
S3_BUCKET=
S3_REGION=
S3_ENDPOINT=
S3_ACCESS_KEY_ID=
S3_SECRET_ACCESS_KEY=
```

Use only the variables the selected implementation actually needs. Keep all secrets server-side; never include secret values in the repository. Validate required configuration at startup/build boundaries with clear, non-secret error messages.

Document a local workflow for installing dependencies, configuring Neon and S3, applying migrations, creating the first admin, starting the Next.js app, running checks, and building for production. Configure deployment for a Next-compatible host (Vercel is a natural fit) and include SPA route behavior through Next itself rather than legacy Vite rewrites.

Do not claim production readiness until environment setup, database migration, secure admin bootstrap, and private S3 access have been verified.

## 11. Quality requirements

- Keep all existing required UI content and user journeys unless an intentional change is explained.
- Do not use mock applicant records or fake API successes in production code.
- Add focused tests for validation edge cases, authorization boundaries, status changes, session expiry/logout, file-upload restrictions, and applicant creation.
- Add at least one integration-level check for database-backed behavior where the repository's test setup permits it; use isolated test configuration and never target production data.
- Run the repository's relevant formatter/linter, TypeScript checks, tests, and production build. Fix regressions introduced by the migration.
- Remove obsolete code/configuration only after confirming the new application no longer relies on it. Keep the migration scoped; do not rewrite marketing copy or invent new business rules.
- Update the README with the new source structure, environment variables, local setup, migrations, deployment steps, admin bootstrap, and S3 setup.

## 12. Acceptance checklist

The work is complete only when all applicable checks below pass:

### Product/UI

- [ ] `/`, `/register`, `/admin/login`, and `/admin/dashboard` render directly and survive refresh/deep links.
- [ ] Homepage sections, navigation anchors, responsive cards, payment methods, footer, and course price/content are retained.
- [ ] Registration includes all current fields/options, client feedback, server validation, private receipt upload, real persistence, and honest success/error states.
- [ ] Admin login, protected dashboard, search/filter, detail view, status update, delete, export, settings, and logout work end-to-end.
- [ ] Keyboard navigation, focus visibility, semantic form labels, modal behavior, and responsive usability are verified.

### Security/data

- [ ] No bearer token or admin secret is stored in localStorage or exposed to client JavaScript.
- [ ] Every admin read/write is server-authorized; unauthenticated and unauthorized requests cannot access applicant or receipt data.
- [ ] Passwords are hashed; sessions expire, rotate, and revoke correctly.
- [ ] Zod/server schemas reject malformed and unauthorized fields; database constraints enforce key invariants.
- [ ] S3 is private; only constrained uploads are accepted; receipt access is short-lived and authorization-checked.
- [ ] Public form and login/upload endpoints have abuse controls; error messages/logs do not expose secrets or unnecessary PII.
- [ ] Migrations and optional Mongo import are repeatable and do not destroy source data.

### Engineering/deployment

- [ ] TypeScript, lint, focused tests, and `next build` pass.
- [ ] Drizzle migrations apply against a non-production Neon database.
- [ ] S3 upload, authorized receipt view, and deletion are tested against a non-production bucket or compatible test service.
- [ ] `.env.example` contains no real credentials.
- [ ] Setup and deployment documentation matches the final implementation.
- [ ] Final summary lists major files changed, checks run, environment variables/services still required, and any migration steps that could not be verified without user-provided infrastructure.
