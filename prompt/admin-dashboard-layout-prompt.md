# Implementation Prompt: Responsive Solfix Admin Dashboard Layout

Implement the Solfix admin dashboard shell and page layout for the Next.js application. Follow [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md), [`secure-auth-and-admin-route-prompt.md`](./secure-auth-and-admin-route-prompt.md), and [`service-request-and-admin-management-prompt.md`](./service-request-and-admin-management-prompt.md). Preserve their authentication boundaries and existing applicant/service-request workflows.

## 1. Required layout model

Use one responsive dashboard shell with two clear modes:

### Desktop and tablet landscape

- A left navigation sidebar and a main content region.
- Sidebar has expanded and collapsed states.
- Expanded sidebar is approximately 250–280 px wide; collapsed sidebar is approximately 68–80 px. Treat these as design guidance, not unbreakable pixel dimensions.
- Main content flexes to use remaining width and never sits underneath the sidebar.
- Keep a stable top header for page title, breadcrumb/context, current administrator, notifications only if implemented, settings, and logout.
- Sidebar collapse/expand must not cause content to become clipped or change the current route.

### Phone and narrow tablet

- Do not squeeze the desktop sidebar into a narrow column.
- Hide the desktop sidebar and use a fixed bottom navigation with the main content above it.
- Include safe-area padding for devices with a home indicator and keep the bottom bar above the operating-system inset.
- Give the main region enough bottom padding so its final buttons, table cards, or form actions are not hidden behind the bottom navigation.
- Support shorter phone viewports with scrollable content and no fixed-height content traps.

Use responsive CSS/Tailwind breakpoints based on available space. Do not select the mode by user-agent or hard-coded phone/tablet detection.

## 2. Dashboard navigation

Include these destinations, protected by server-side admin authorization:

- **Overview** — `/admin/dashboard`
- **Applicants** — the current applicant-management view
- **Service Requests** — the service request queue and details
- **Settings** — admin account/security preferences

The active destination must be visually and semantically clear. Expanded desktop items show icon and text; collapsed items show accessible tooltips/labels and must remain keyboard-operable. On phones, bottom navigation shows concise icon+label destinations and a visible active state. If there are more destinations than comfortably fit, do not shrink labels to unreadable sizes; choose a clearly labeled “More” menu or simplify the navigation with the owner.

Do not expose admin navigation on public pages. Logout belongs in an administrator account/menu area, not as an ambiguous bottom-nav destination.

## 3. Shared shell structure

Build the layout in reusable parts:

- Server-protected dashboard layout that validates session, admin role, active account, and required MFA before rendering private content.
- Sidebar navigation component for desktop/tablet.
- Mobile bottom navigation component for phones.
- Responsive main-content wrapper.
- Shared page header/title region.
- Optional breadcrumb only when it clarifies nested navigation.
- Shared loading, error, and empty-state regions consistent with the site's error-handling prompt.

Use semantic landmarks (`aside`, `nav`, `header`, `main`) and a single logical page `h1`. Keep server data access out of client-only layout components. Do not turn the entire dashboard into a client component to support collapse animation or navigation state.

## 4. Desktop sidebar behavior

- Provide a button with an accessible name that reflects the action: **Collapse sidebar** / **Expand sidebar**.
- Set `aria-expanded` and an appropriate relationship to the sidebar.
- Animate width/label appearance subtly; respect reduced motion.
- Prevent label text from overlapping icons when collapsed.
- Keep active route state, hover, keyboard focus, and disabled states distinguishable with the Solfix dark palette and restrained brand accent.
- Optionally remember the collapsed preference locally; this preference is non-sensitive. Never persist credentials, session tokens, applicant data, or request details in local storage.
- Ensure collapse does not cause a layout jump that loses keyboard focus or hides the current content.

## 5. Main content and dashboard page composition

### Overview

- Header: **Overview** or **Dashboard** with a short context line.
- Primary metrics: **Total Applicants**, **Pending**, **Approved**, **Rejected**.
- A separate **New Service Requests** metric may be added only if it uses the service request data and route.
- Keep any recent activity/list bounded and link to the relevant management page.
- Show loading skeletons with stable dimensions; show an empty state when data is genuinely empty.

### Applicants

- Keep applicant search, status filter, refresh, Excel export, detail view, status update, and confirmed delete.
- Use a responsive desktop table when there is sufficient width.
- On phone, use stacked applicant cards or a well-designed compact list; do not make a user horizontally scroll across an oversized table to reach every action.
- Put less frequent row actions in an accessible overflow menu if needed, not behind hover-only controls.

### Service Requests

- Keep this as a distinct queue with request category, status, budget range, preferred contact method, and key contact actions.
- Use responsive cards/list rows on phones and a table on larger widths.
- Make Call/WhatsApp actions accessible and only show WhatsApp when a valid confirmed number exists.
- Keep sensitive request details private and load a detail view only for authorized admins.

### Settings

- Separate account identity, password, MFA, and recovery-code actions into clear sections.
- Require the relevant step-up authentication for sensitive changes.
- Keep destructive or recovery operations visibly distinct and confirm them without using a misleading success state.

## 6. Mobile bottom navigation behavior

- Keep the bar fixed to the viewport bottom with `env(safe-area-inset-bottom)` support.
- Use a solid/appropriately opaque background and top border/shadow so content behind it does not reduce contrast.
- Provide at least a practical touch target (about 44 px square) and concise visible labels.
- Add `aria-current="page"` to the active route link.
- Ensure keyboard focus is not covered by the fixed bar; allow page scroll to move focus targets above it.
- Avoid placing destructive actions, logout, or a complex multi-step menu directly in the bottom bar.
- Use native links for navigation so browser history, open-in-new-tab, and accessibility behavior remain predictable.
- Do not animate the bar in/out on every scroll; keep it stable unless there is a measured, accessible reason to change it.

## 7. Visual and interaction quality

- Keep dashboard styling coherent with Solfix's professional dark admin interface and clear status colors.
- Use spacing, type, contrast, and surface hierarchy consistently; do not reduce labels or controls to fit the sidebar.
- Use responsive grid/flex layouts and fluid widths rather than fixed page widths.
- Preserve visible focus, hover, selected, loading, error, and disabled states.
- Follow `scroll-animation-quality-prompt.md` for motion; navigation must remain immediately usable.
- Follow `readable-multiline-code-style-prompt.md`; keep page components readable and avoid a single giant dashboard JSX tree.

## 8. Acceptance criteria

- [ ] Desktop shows a collapsible left sidebar and a separate main area without overlap.
- [ ] Sidebar collapse preserves navigation, accessible labels, current route, and keyboard focus.
- [ ] Phone layout replaces the sidebar with bottom navigation and a usable main content region.
- [ ] Safe-area and bottom padding prevent the navigation from covering content.
- [ ] Applicant and service request pages remain separate and responsive.
- [ ] Dashboard links and data are protected server-side; direct requests without authorization are denied.
- [ ] Tables become usable cards/compact lists on narrow screens, with every action reachable.
- [ ] Loading, empty, and error states do not cause layout shifts or obscure controls.
- [ ] Keyboard, screen-reader, reduced-motion, and touch behavior are verified.
- [ ] Formatter, lint, type-check, tests, and production build pass.

Report the desktop and phone breakpoints selected, tested viewport sizes, navigation behavior, and any accessibility/performance checks.
