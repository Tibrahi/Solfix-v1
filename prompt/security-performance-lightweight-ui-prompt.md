# Implementation Prompt: Secure, Lightweight, Fast-Rendering Solfix UI

Use this prompt when implementing or optimizing Solfix. The target application is Next.js App Router with TypeScript, Neon/PostgreSQL and Drizzle, Better Auth, private S3 storage, and Tailwind CSS. Refer to [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md) for the architecture and [`readable-multiline-code-style-prompt.md`](./readable-multiline-code-style-prompt.md) for code-formatting expectations.

Improve security, initial rendering, interaction responsiveness, bundle size, and storage efficiency without removing existing user journeys or adding unnecessary infrastructure. Measure before and after; do not claim performance gains based on intuition alone.

## 1. Security is a baseline, not an optional optimization

- Keep database access, auth/session checks, password hashes, OTP/MFA secrets, S3 credentials, and signed-URL creation in server-only modules.
- Enforce authentication, role, account status, and MFA completion on the server for every protected page, server action, route handler, export, and file access.
- Validate all untrusted input at the server boundary with a strict schema. Normalize and bound strings; allowlist statuses, sort fields, and filters; use parameterized database queries.
- Protect state-changing requests against CSRF using the auth framework's supported mechanisms and origin checks where appropriate.
- Use secure, HttpOnly, SameSite cookies; never store auth tokens in localStorage/sessionStorage.
- Hash passwords with an approved password-hashing algorithm. Store only hashed OTP/reset/invitation/recovery artifacts as supported; expire and consume one-time artifacts safely.
- Rate-limit login, OTP, password recovery, registration, upload signing, and other abuse-prone public operations.
- Keep S3 private. Restrict upload types and size, use generated object keys, and return short-lived receipt URLs only after server-side authorization.
- Prevent XSS by using framework-safe rendering; do not add unsafe HTML rendering for user-supplied content. Escape or safely render notes and applicant data.
- Avoid leaking secrets, session tokens, OTPs, backup codes, signed URLs, or applicant PII in logs, errors, client props, analytics, or source maps.
- Add appropriate security headers and a carefully tested Content Security Policy. Keep the policy compatible with the selected fonts/icons, image hosts, and authentication flows without broad unsafe allowances.
- Return explicit errors and correct status codes. Do not silently fall back to mock data, in-memory production storage, or success-shaped responses.

Do not trade security for speed. Do not disable authorization, validation, password hashing, CSRF defenses, or auditability to reduce latency.

## 2. Lightweight Next.js architecture

- Prefer Server Components for pages and data that do not need browser interaction.
- Keep `"use client"` boundaries small and close to interactive controls. Do not mark the entire application or dashboard as a client component.
- Keep auth, Neon, Drizzle, S3, and email modules server-only; use explicit server-only boundaries where supported.
- Avoid fetching data twice in a Server Component and a client effect. Choose one authoritative data path and pass only the minimal display data.
- Avoid unnecessary client-side global state, repeated context providers, hydration-only rendering, and large client component trees.
- Use React keys correctly and avoid state updates that re-render unrelated page sections.
- Add memoization only when profiling identifies a real problem. Do not add blanket `memo`, `useMemo`, or `useCallback` that makes code harder to maintain without measurable benefit.
- Keep features cohesive. Avoid speculative abstractions, duplicate libraries, and unnecessary packages.
- Use code splitting for heavy features that are not needed on initial view (for example Excel export tooling) and load them only when requested.
- Keep source readable and multi-line. Do not minify application source manually or compress logic into one-line code to reduce the file size.

## 3. Database and data-transfer efficiency

- Select only the columns required by each view. Never fetch full records including hashes, internal identifiers, or large fields when the UI does not need them.
- Paginate applicant results on the server; do not load an unbounded table into browser memory.
- Add indexes based on actual query patterns and validate them with realistic development data. Do not add indexes blindly.
- Use bounded search inputs and safe query construction. Avoid full-table scans for routine dashboard requests where a suitable indexed strategy is available.
- Avoid N+1 queries and repeated database calls. Batch or join where it clearly improves the measured workload.
- Do not cache personalized applicant/admin responses in a shared public cache. Use explicit private/no-store caching for sensitive data.
- Cache only safe public content; define revalidation and invalidation deliberately.
- Keep statistics efficient. Aggregate in SQL when appropriate instead of loading every applicant row to the server for each dashboard visit.
- Store payment-proof files in private S3 and store only object keys and small metadata in PostgreSQL. Never store base64 images in JSON rows.
- Enforce file size limits and retention policy. Clean up abandoned staged uploads and deleted applicant files safely; do not leave unlimited orphan objects.
- Do not retain duplicate exports, temporary uploads, or redundant serialized data in the repository or database.

## 4. Frontend and asset performance

- Optimize images with Next.js image handling or a verified equivalent: correct dimensions, responsive sizes, modern formats where supported, lazy loading below the fold, and eager/high-priority loading only for the true hero asset.
- Set image aspect ratios to prevent layout shift. Avoid enormous remote source images for small cards.
- Use a small, approved set of image/font/icon sources. Prefer locally optimized assets and avoid duplicate remote font requests.
- Use `next/font` or another supported optimized font integration. Ensure fonts do not block text rendering and provide sensible fallbacks.
- Keep Google Material Symbols or other icon assets consistent and avoid shipping a large icon library to every route when only a few icons are used.
- Remove unused packages, duplicate dependencies, dead assets, and obsolete code only after verifying no route relies on them.
- Avoid embedding large base64 images, fonts, or data blobs in source or HTML.
- Keep animations subtle and GPU-friendly. Follow [`scroll-animation-quality-prompt.md`](./scroll-animation-quality-prompt.md), respect reduced motion, and do not animate layout-heavy properties continuously while scrolling.
- Prevent cumulative layout shift by reserving space for images, banners, form feedback, and asynchronously loaded content.

## 5. Fast, responsive interface behavior

- Make the most important content and primary actions available in the initial render; do not block the homepage on analytics, decorative animation, or non-critical requests.
- Keep loading states localized and purposeful. Do not put an unnecessary full-screen loader in front of server-rendered content.
- Give registration and admin forms immediate local validation feedback and submit to the server with clear pending, success, and error states.
- Prevent duplicate submissions while a request is pending without blocking unrelated navigation.
- Use server actions/route handlers efficiently; avoid unnecessary polling and repeated refetching.
- Keep the dashboard table usable on mobile with responsive layouts or a carefully designed compact representation, not an unusable wide table.
- Ensure nav, consent controls, dialogs, tables, and forms work with touch, keyboard, and assistive technology.
- Do not use scroll hijacking, excessive parallax, auto-playing heavy media, or blocking transitions.

## 6. Performance budgets and measurement

Record a baseline before changing performance-sensitive code, then report comparable results after changes.

Use production builds and representative routes. Aim for:

- Core Web Vitals targets on the public landing page: LCP at or under 2.5 seconds, INP at or under 200 ms, and CLS at or under 0.1 under a documented test profile.
- A small initial client JavaScript payload; set and report a route-level budget appropriate to the final build and avoid shipping heavy dashboard/export/auth code to the public homepage.
- No render-blocking optional analytics or third-party scripts before consent.
- No avoidable large layout shifts, long main-thread tasks, or console/hydration errors.

Do not claim these targets pass based only on source inspection. Measure with the production build and an available browser/Lighthouse or Web Vitals tool. If the test environment cannot produce reliable field-like metrics, report the environment and use bundle/build analysis plus repeatable lab measurements without presenting them as real-user metrics.

Only add bundle-analyzer or profiling tools when needed to find a concrete issue; do not add permanent tooling without documenting its use.

## 7. Maintainability and footprint

- Prefer a small number of well-supported dependencies over an overlapping library for every concern.
- Keep package scripts real, documented, and tied to working commands; follow [`database-tooling-and-package-scripts-prompt.md`](./database-tooling-and-package-scripts-prompt.md) for database operations.
- Do not create generated bundles, build output, large logs, duplicate lockfiles, or temporary artifacts in the source tree.
- Keep code changes surgical. Do not rewrite unrelated modules while optimizing one route.
- Do not use extreme code golf, generated one-line source, or excessive abstraction to make a repository appear smaller.
- Keep code and UI clear enough that another engineer can safely maintain the security boundaries.

## 8. Required validation and handoff

Add focused tests for security boundaries or performance behavior changed by the task. Before handoff:

- [ ] Check that unauthenticated/unauthorized requests cannot read or mutate admin/applicant/receipt data.
- [ ] Check input validation, status allowlists, file limits, and error paths.
- [ ] Check that sensitive responses are not publicly cached and no secrets/PII leak to client bundles or logs.
- [ ] Verify public homepage does not load admin-only bundles or optional analytics before consent.
- [ ] Verify applicant queries are bounded and dashboard refresh/search does not create duplicate requests.
- [ ] Check responsive layouts, keyboard operation, reduced-motion behavior, and no layout shift on target routes.
- [ ] Run formatter, lint, type-check, tests, and production build.
- [ ] Compare measured bundle/performance results against the recorded baseline and state the actual values.
- [ ] Confirm package/asset removals are unused and that no user data or secrets were committed.

In the final handoff, summarize security controls, measured improvements, commands/tests run, remaining bottlenecks, and any target that could not be verified. Do not claim “secure,” “fast,” or “production-ready” without stating the evidence.
