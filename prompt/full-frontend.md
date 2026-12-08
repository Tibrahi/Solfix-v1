# Solfix Frontend — Complete Implementation Guide

This document describes the frontend that is present in this repository, following it from the HTML document and React boot sequence through every route, page, reusable component, interaction, API call, styling decision, and build/deployment setting. It is an implementation guide, not a proposal: statements below are based on the checked-in source.

## 1. What the frontend is

The frontend is a React single-page application built with Vite. It provides:

- A public course-marketing homepage for Solfix Tech Company's electronics-repair training.
- A public applicant registration form that submits application data to the backend.
- An administrator login screen.
- A browser-side protected admin dashboard for viewing, searching, updating, deleting, and exporting applicants, plus editing administrator credentials.

The app uses React Router for client-side paths and Tailwind utility classes for most component styling. Most icons are inline SVG; applicant spreadsheet export uses `xlsx`. HTTP calls use the browser's native `fetch`, not Axios.

## 2. Source map

```text
frontend/
├── index.html                 HTML shell, metadata, runtime config placeholder, Tailwind CDN
├── package.json               Scripts and frontend dependencies
├── vite.config.js             React plugin and production build settings
├── vercel.json                SPA fallback rewrite
└── src/
    ├── main.jsx                React entry point and router provider
    ├── App.jsx                 Route definitions and token-presence guard
    ├── config.js               API URL resolution, endpoint map, request helper
    ├── index.css               Global CSS defaults and small custom animations
    ├── assets/
    │   └── sol_fix.png         Imported Solfix logo
    ├── components/
    │   ├── Loading.jsx         Timed initial full-screen logo/loading overlay
    │   ├── Navbar.jsx          Public navigation, mobile menu, admin menu/logout
    │   ├── Hero.jsx            Homepage lead section and registration CTA
    │   ├── CurriculumSection.jsx
    │   ├── CourseSection.jsx
    │   ├── Benefits.jsx
    │   ├── BonusSection.jsx
    │   ├── PaymentMethods.jsx
    │   └── Footer.jsx
    └── pages/
        ├── Home.jsx            Homepage section composition
        ├── Register.jsx        Applicant form, validation, upload, success modal
        ├── AdminLogin.jsx      Login form and local token storage
        └── AdminDashboard.jsx Admin applicant management and credential settings
```

There are two logo files in the tree: the imported `src/assets/sol_fix.png` and `public/sol-fix.png` referenced as the favicon in HTML.

## 3. HTML document and startup sequence

### `index.html`

The HTML shell sets the document language to English, UTF-8 encoding, responsive viewport, favicon, page title, description, and search keywords for the electronics repair academy in Kigali, Rwanda. It also:

- Loads Tailwind CSS from `https://cdn.tailwindcss.com` at runtime.
- Extends Tailwind's palette with `solfix.red` (`#DC2626`), `solfix.dark` (`#111111`), and `solfix.gray` (`#1F1F1F`).
- Loads Inter from Google Fonts and preconnects to Google's font hosts.
- Defines a small global reset/body font rule and a `.loader` spinner animation inline.
- Initializes `window.APP_CONFIG` to an empty object if one does not already exist. This is a placeholder for runtime API URL injection; it does not itself assign an API URL.
- Provides the `#root` mount node and loads `/src/main.jsx` as a module.

The inline `.loader` style is separate from the React loading component: `Loading.jsx` uses Tailwind animation classes and a custom loading-bar class from `index.css`.

### `src/main.jsx`

`main.jsx` imports global CSS and renders `<App />` into `#root` using React 19's `createRoot`. The app is wrapped in `StrictMode` and `BrowserRouter`, enabling development checks and browser-history routing.

### `src/App.jsx`

`App` renders the shared timed `Loading` overlay above the route switch, then defines:

| Path | Page | Access handling |
|---|---|---|
| `/` | `Home` | Public |
| `/register` | `Register` | Public |
| `/admin/login` | `AdminLogin` | Public |
| `/admin/dashboard` | `AdminDashboard` | Wrapped by `ProtectedRoute` |
| Any other path | Redirect to `/` | `Navigate` with replacement |

`ProtectedRoute` checks only whether `localStorage.adminToken` exists. It redirects to `/admin/login` when there is no token; it does not validate the token with the server before rendering. The dashboard performs a separate check for both the token and serialized `adminUser`, and makes authenticated API requests when it loads.

## 4. API configuration and request behavior

### Base URL resolution (`src/config.js`)

`resolveApiBaseUrl()` selects the API base URL in this order:

1. `import.meta.env.VITE_API_URL`, with one trailing slash removed.
2. `window.APP_CONFIG.API_URL`, also with one trailing slash removed.
3. `http://localhost:5000/api`.

The source comments call out that production deployments on separate Render frontend/backend domains need `VITE_API_URL` configured. The HTML's empty `APP_CONFIG` object is not enough on its own. API paths are constructed centrally:

- `/admin/login`, `/admin/logout`, `/admin/verify`, `/admin/credentials`
- `/applicants` and `/applicants/:id`
- `/admin/stats`
- `/health`

### `apiRequest(endpoint, options)`

The helper is used by dashboard operations, not by the registration or login forms. It:

- Reads `adminToken` from local storage and adds `Authorization: Bearer …` unless `options.requireAuth === false`.
- Adds JSON content type by default and merges caller-supplied headers.
- Defaults `credentials` to `same-origin`.
- Retries failed requests once by default, with a short exponential delay; callers can override the retry count.
- Parses JSON when the response content type is JSON, otherwise returns a `{ message }` object from response text.
- On HTTP 401, removes both admin local-storage entries and redirects to `/admin/login` unless already there.
- Stops retries for most 4xx responses, and throws a generic production error or the underlying development error.

`checkApiHealth()` performs a direct GET to the health endpoint and returns a `{ healthy, data/error, apiUrl }` result. No current page calls it.

### Frontend API operations

| UI action | Request |
|---|---|
| Submit registration | `POST /applicants`, JSON form payload; direct `fetch` |
| Admin sign-in | `POST /admin/login`, `{ identifier, password }`; direct `fetch` |
| Load dashboard | `GET /applicants` and `GET /admin/stats`; `apiRequest` |
| Search/filter applicants | `GET /applicants?search=…&status=…`; `apiRequest` |
| Change applicant status | `PATCH /applicants/:id`, `{ status }`; `apiRequest` |
| Delete applicant | `DELETE /applicants/:id`; `apiRequest` |
| Update admin settings | `PUT /admin/credentials`, credentials and current password; `apiRequest` |
| Navbar logout | `POST /admin/logout` with bearer token, direct `fetch` |
| Dashboard logout | No request; removes local storage and navigates to login |

The frontend expects the applicant list response to expose `applicants`, stats to expose `stats`, login to expose `token` and `admin`, and credential updates to expose `message` and `admin`. The backend files currently provide those response shapes.

## 5. Visual system and responsive approach

Most page and component markup uses Tailwind utility classes directly in JSX. The general public-site appearance alternates white content sections with a black navigation/hero/footer and uses black, white, and gray text, rounded cards, subtle borders, and hover transitions. The admin dashboard uses a separate dark zinc palette with indigo accents and semantic amber/green/rose status colors.

The layout uses common Tailwind breakpoints:

- Single-column defaults for small screens.
- `sm:` adjustments for forms and cards.
- `md:` desktop navigation, multi-column layouts, and larger spacing.
- `lg:` wider two-column and three-/four-column compositions.

### `src/index.css`

Global CSS establishes border-box sizing, zero margins/padding, smooth document scrolling, Inter/system fallback fonts, dark body defaults, antialiasing, a base line-height, heading and paragraph typography, minimal dark scrollbar styling, a dark selection highlight, and a visible `:focus-visible` outline. It also sets image defaults, inherits the font into form controls, removes list markers, provides a responsive `.container` helper, and defines the loading-bar keyframes/class.

Components mostly use Tailwind's own layout and spacing utilities rather than the `.container` helper. The HTML document and React stylesheet both contain reset-like rules.

## 6. Public homepage, top to bottom

### Page composition (`pages/Home.jsx`)

The homepage is a white, full-height shell. Its exact section order is:

1. `Navbar`
2. `Hero`
3. `CurriculumSection`
4. `CourseSection`
5. `Benefits`
6. `BonusSection`
7. `PaymentMethods`
8. `Footer`

The content sections are inside `<main>`. The navbar is sticky; no separate page-level state or API data is used on the homepage.

### Navigation (`components/Navbar.jsx`)

The navbar is black with a translucent background, backdrop blur, a bottom border, and a 64-pixel inner row. The brand logo links home, with the SOLFIX wordmark hidden on narrow screens.

On desktop, the menu includes Home, Curriculum, Benefits, Register, and either Login or an admin account menu. Curriculum and Benefits link to homepage section IDs; when clicked from another path, the desktop handler navigates to `/#curriculum` or `/#benefits` using `window.location.href`. Register routes to `/register`.

At mobile widths, a menu button toggles an expandable navigation panel. The panel includes Home, Curriculum, Benefits, Register, and either Login or logged-in account details, Dashboard, and Logout. `handleNavClick` closes the panel and scrolls smoothly to an ID only when the current pathname is `/`. When invoked from another path, it does not itself navigate to the homepage.

Authentication display state is initialized from `adminToken` and `adminUser` in local storage. A `storage` event listener synchronizes changes made in another browser tab. The account dropdown closes on outside mouse clicks. The desktop account menu includes a Dashboard link, a “Profile Settings” item that also navigates to the dashboard, and Logout. Logout attempts the backend logout request, ignores request failures, clears both local storage entries, resets navbar state, and navigates home.

### Hero (`components/Hero.jsx`)

The hero is a black, responsive two-column section. On mobile the copy is centered above the image; on large screens the copy is left-aligned beside it. It contains:

- A “Limited Seats Available” badge.
- The headline “Electronic Devices Repair Training,” with “Devices” muted gray.
- A short board-level repair training introduction.
- A primary “Register Now” link to `/register`.
- A secondary “View Curriculum” anchor to `#curriculum`.
- Two claims beneath the buttons: hands-on training and certificate included.
- A lazy-loaded external Unsplash image with descriptive alt text.

### Curriculum (`components/CurriculumSection.jsx`)

This white section is the `#curriculum` anchor target. Four curriculum modules are held in a local array and shown as a one-column mobile / two-column large-screen card grid:

1. **Hardware Fundamentals** — laptop disassembly/reassembly, hardware diagnostics, and schematic/board analysis.
2. **Power & Circuit Repair** — power/charging circuits, motherboard repair, and peripheral/port repair.
3. **Firmware & Software** — BIOS/UEFI recovery, storage/RAM/data recovery, and advanced testing/quality control.
4. **Advanced Techniques** — soldering/component rework, display/GPU/video repair, and thermal/fan systems.

Each card has a fixed-height image with a dark gradient and category title overlaid, followed by three topic/description rows. A separate case-study panel follows the cards. Images are external and lazy-loaded.

### Course offer (`components/CourseSection.jsx`)

The `#courses` white section presents one centered “Board Level Repair Masterclass” card. Its image header includes an “All-Inclusive Program” badge and course title. The body is a two-column layout at medium widths:

- “What's Included”: six listed topics covering laptop repair, MacBook logic boards, mobile motherboards, schematics, BIOS/UEFI, and soldering.
- “Program Details”: three-month intensive duration, hands-on practical format, official certificate, and lifetime access.
- Price: **250,000 RWF**.
- “Enroll Now” links to `/register`.

### Benefits (`components/Benefits.jsx`)

The white `#benefits` section uses a one-/two-/three-column responsive grid with six image cards:

- Certificate after training.
- Unlimited sit-ins.
- Exclusive group support.
- Professional mentors.
- Hands-on diagnostics.
- Step-by-step repair guide.

Each card has a short description, a cropped lazy-loaded external image, and a hover treatment.

### Free bonuses (`components/BonusSection.jsx`)

The next white section has four responsive cards (one column on mobile, two at small sizes, four at large widths): Quick Reference Guide, Fault Finding Flowcharts, Tools & Equipment Guide, and Component Identification Guide. The content is static, with external lazy-loaded imagery.

### Payment options (`components/PaymentMethods.jsx`)

The final public content section lists MTN Mobile Money, Airtel Money, Bank of Kigali, and Equity Bank in a two-column mobile / four-column medium-width grid. Each item has a logo, name, and a colored, lightly tinted logo background. It ends with a notice that flexible payment plans are available by contacting Solfix. Logos are a mix of remote URLs and embedded base64 data.

### Footer (`components/Footer.jsx`)

The black footer uses a one-column mobile / four-column medium-width grid. The brand takes two columns on wider screens and includes the logo, short academy description, and Facebook, Instagram, YouTube, and WhatsApp links. The other columns provide curriculum/benefits/registration quick links and Kigali contact details (phone, email). A bottom border separates the current-year copyright.

## 7. Registration page and applicant journey

### Layout and fields (`pages/Register.jsx`)

The registration page uses a black background, shared navbar and footer, and a centered `max-w-3xl` content column. It begins with a back-to-home link, logo, “Course Registration” heading, and an explanation. The form is a bordered dark panel with one column on mobile and two columns from medium widths.

Form state contains:

| Field | Required in frontend | Input and options |
|---|---:|---|
| `fullName` | Yes | Text |
| `email` | Yes | Email |
| `facebookName` | No | Text |
| `presentWork` | No | Text |
| `presentAddress` | No | Text |
| `mobileNumber` | Yes | Telephone; `maxLength={9}` |
| `desiredCourse` | Yes | `boardlevel` option, labelled Board Level Repair Masterclass — 250,000 RWF |
| `trainingFormat` | Yes | Full-time/in-person, part-time/evenings, weekend classes |
| `paymentMode` | Yes | MTN, Airtel, Bank of Kigali, or Equity |
| `paymentProof` | No | PNG/JPG image upload, stored as a data URL |
| `additionalNotes` | No | Four-row textarea |

Required indicators are shown for the required fields. Each field is controlled by React state. Editing a field clears that field's current validation error.

### Validation and image upload

Before sending, the page requires a non-empty full name, a basic email pattern, a non-empty phone number whose digits-only value has exactly nine digits, a course, a training format, and a payment mode. Errors are shown beside the corresponding fields, and the request is not sent until all these checks pass.

The phone input's displayed example uses a leading zero, but the field limits input to nine characters and validation checks for nine digits after stripping non-digits. This is the exact current UI/validation behavior.

The optional upload accepts MIME types `image/png`, `image/jpeg`, and `image/jpg`. `FileReader` converts the selected file to a data URL, stores it in both preview state and `formData.paymentProof`, and shows a thumbnail. The frontend does not check the file size. An unsupported MIME type sets a payment-proof error.

### Submit, error, and success states

On submit, the page POSTs the entire form state as JSON to the applicants endpoint. It disables the submit button and shows “Submitting…” while the request is pending. A non-OK response becomes a visible submission error; success opens a centered overlay modal thanking the applicant and saying Solfix will contact them within 24 hours.

The modal's Done button closes it and resets the form fields and image preview. No separate registration confirmation route is used. The shared footer remains after the page content.

## 8. Administrator login and authentication display

### Login (`pages/AdminLogin.jsx`)

The login screen is a centered, narrow panel on a black full-viewport background. It includes the logo, “Admin Portal” heading, short description, and a dark bordered form with:

- An identifier field accepting email, phone, or username; it is marked required and uses `autocomplete="username"`.
- A required password field with `autocomplete="current-password"`.
- A show/hide password control with an `aria-label` that reflects the current action.
- Inline error feedback and a submit button that changes to a spinner and “Signing in…” while waiting.

The page POSTs `{ identifier, password }` to `/admin/login`. On success, it stores the returned token as `adminToken` and the returned admin object as serialized `adminUser`, then navigates to `/admin/dashboard`. On failure, it logs the error and displays the message. There is no separate client-side pre-validation beyond the browser's required-field checks.

## 9. Administrator dashboard

### State and initial data

`pages/AdminDashboard.jsx` tracks applicants, stats, loading, search text, status filter, selected applicant, applicant-detail modal visibility, settings-modal visibility, current admin, settings form values, and settings success/error feedback.

On mount it reads the token and user from local storage. If either is absent, it navigates to `/admin/login`; otherwise it parses the admin JSON and loads applicants and statistics in parallel. The page has a full-screen “Loading workspace…” state until the initial request completes. API failures are logged; session-related errors trigger local credential removal/navigation when detectable.

### Header and statistics

The dashboard has its own sticky dark header (it does not use the public navbar). It shows a compact Solfix mark and “Solfix Admin,” the current username, a settings button, and a logout button.

When stats are present, four cards show total applicants, pending, approved, and rejected counts. The backend also returns recent-submission and course-distribution statistics, but the dashboard does not display those values.

### Search, status filter, refresh, and export

The actions panel includes:

- Search text for name, email, or phone. It runs on Enter; typing alone does not submit a request.
- A status selector for all, pending, approved, and rejected. Changing the selector alone does not submit; the next search request uses its current value.
- Export Excel, which exports the applicants currently held in frontend state. The workbook contains applicant contact/course/payment/status fields and a localized submission date, and downloads as `Solfix_Applicants_YYYY-MM-DD.xlsx`.
- Refresh, which reloads the full list and stats.

Search builds URL parameters and replaces the displayed applicants with the API result. Refresh and post-mutation refresh load the unfiltered list; the search and status controls themselves are not reset.

### Applicants table and row actions

The table sits inside a horizontally scrollable container for narrow viewports. Its columns are Name, Email, Phone, Course, Status, and Actions. Empty results show a message encouraging the admin to share the registration form.

For each applicant:

- The course display removes any suffix after `" - "` (for example, the price).
- Status appears as a colored pill: amber for pending, green for approved, rose for rejected.
- A view button opens applicant details.
- An inline selector sends a PATCH when status is changed, updates local list state, then reloads dashboard data.
- A delete button asks for browser confirmation, calls DELETE, removes the row locally, then reloads the data.

### Applicant detail modal

The modal is scrollable and capped to 90% viewport height. If a payment proof data URL exists, it shows the receipt image. The details grid displays full name, email, phone, Facebook name, work, address, course, training format, payment mode, status, optional notes, and localized submission time. Missing optional fields display fallback text. Close controls dismiss the modal.

### Admin settings modal

The settings overlay provides email, phone, username, current password, optional new password, and new-password confirmation fields. It compares the new password and confirmation in the browser before submitting. The current password is required.

On submit it sends a PUT request containing the editable credentials and current password; an empty new password is omitted. On success it shows the server message, clears the password fields, updates `adminUser` in local storage and React state, and retains the other form values. Errors appear inline. Cancel and the close icon dismiss the modal and clear its message.

### Dashboard logout

The dashboard's own logout button removes `adminToken` and `adminUser` from local storage and navigates to `/admin/login`. Unlike the public navbar's logout handler, this path does not call the backend logout endpoint.

## 10. Accessibility and interaction notes

Existing accessibility-supporting details include meaningful image alt text, native labels/inputs in most form areas, required input semantics on login, visible keyboard focus styling, an accessible label for the login password toggle and mobile menu button, semantic headings, and `rel="noopener noreferrer"` on external links opened in a new tab.

The frontend uses buttons/links for most actions and provides text alongside key icons. Some icon-only dashboard controls use `title` attributes rather than explicit accessible names; the applicant/settings modal markup does not implement dialog roles, focus trapping, Escape-to-close handling, or focus restoration. These are observations about current source, not additional features.

## 11. Build, dependencies, and deployment settings

`frontend/package.json` defines:

- `npm run dev` — Vite development server.
- `npm run build` — production Vite build.
- `npm run lint` — ESLint over the frontend project.
- `npm run preview` — preview the built output.

Runtime dependencies are React, React DOM, React Router, React Icons, and `xlsx`. Vite, its React plugin, ESLint, and React ESLint plugins are development dependencies. In current source, icons are primarily inline SVG; `react-icons` is listed as a dependency but not used by the inspected frontend components.

`vite.config.js` enables the React plugin, sets the base path to `/`, outputs production files to `dist`, and disables source maps. `frontend/vercel.json` rewrites non-API paths without file extensions to `/index.html`, supporting direct navigation to client-side routes.

Tailwind is loaded from the CDN in `index.html`; it is not configured as a local build-time Tailwind/PostCSS dependency in the frontend package manifest. Therefore the source's actual styling setup is CDN Tailwind plus imported global CSS, rather than a package-managed Tailwind build pipeline.

## 12. Important scope and implementation facts

- The public content, course, modules, benefits, bonuses, prices, and payment methods are hard-coded in frontend components; they are not fetched from a CMS or backend.
- The homepage's marketing and payment logos use external image hosts and can depend on those hosts being reachable. Some payment logos are embedded data URLs.
- The shared loading overlay is time-based: it appears for 1.5 seconds after mounting, rather than waiting for network or route readiness.
- The dashboard's route guard checks local token presence only; server authorization is enforced by protected backend endpoints.
- The registration flow sends the optional payment image inline as a base64 data URL in JSON.
- The course registration form offers one course option, despite broader marketing copy about multiple device types.
- The dashboard has applicant search, status updates, delete, export, details, and credential settings; it does not provide charts or display every statistic returned by the backend.
- Repository-level README files describe some broader architecture and feature claims that do not exactly match the frontend source. For frontend behavior, follow this guide and the actual `frontend/src` implementation.

## 13. Source references

- App/bootstrap: `frontend/index.html`, `frontend/src/main.jsx`, `frontend/src/App.jsx`
- Configuration: `frontend/src/config.js`
- Global style and Vite: `frontend/src/index.css`, `frontend/vite.config.js`
- Public pages: `frontend/src/pages/Home.jsx`, `frontend/src/pages/Register.jsx`
- Admin pages: `frontend/src/pages/AdminLogin.jsx`, `frontend/src/pages/AdminDashboard.jsx`
- Shared/public components: `frontend/src/components/`
- SPA hosting rewrite: `frontend/vercel.json`
