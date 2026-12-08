# Implementation Prompt: Responsive Layouts That Adapt to Screen Size

Make the Solfix application adapt cleanly to the available viewport and component space across phones, tablets, laptops, desktops, landscape orientation, zoom levels, and assistive-technology text scaling. Follow [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md), the dashboard layout in [`admin-dashboard-layout-prompt.md`](./admin-dashboard-layout-prompt.md), and the content inventory in [`frontend-content-preservation-prompt.md`](./frontend-content-preservation-prompt.md).

“Detect screen size and respond” means use responsive CSS/layout rules by default—not device sniffing or brittle JavaScript checks. The user must be able to resize, rotate, zoom, and change text size without broken layout or a page reload.

## 1. Responsive implementation strategy

- Use mobile-first Tailwind breakpoints and CSS Grid/Flexbox based on content needs.
- Define breakpoints centrally and use the smallest set that meaningfully changes the layout. Choose breakpoints when the content no longer fits, not by guessing a device brand/model.
- Use fluid sizing (`min()`, `max()`, `clamp()`, flexible columns, and `minmax()` where appropriate) for typography, spacing, images, and containers.
- Use CSS container queries for components whose layout depends on their own available width rather than the whole viewport.
- Keep the viewport metadata correct in the root document.
- Use `ResizeObserver` or a client-side media-query hook only when behavior truly depends on measured element size and CSS cannot express it.
- If JavaScript must read a viewport/media query, handle server rendering and hydration safely; do not render one layout on the server and a conflicting one after hydration.
- Never use user-agent parsing, device-name detection, or fixed screen classes that misclassify resized windows.

## 2. Layout requirements by page

### Public homepage

- Navbar changes from desktop links to a functional mobile menu at the chosen content breakpoint.
- Hero stacks text and imagery on narrow screens and uses a balanced side-by-side layout when space allows.
- Curriculum, course, benefits, bonus, and payment grids adapt column count without clipped cards or uneven overflow.
- Footer columns collapse in a readable order.
- Images scale fluidly with a stable aspect ratio and do not force horizontal scrolling.
- Section anchor navigation remains visible beneath the sticky navbar and works after resize/orientation changes.

### Registration and auth forms

- Use a readable single-column form on phones and a two-column form only where the available width supports it.
- Keep labels, fields, errors, selects, upload control, submit button, dialogs, OTP inputs, and password controls within the viewport.
- Prevent long error messages, email addresses, and user-entered text from pushing controls off-screen.
- Dialogs should fit short viewports, scroll internally when necessary, and keep close/save actions reachable.
- Respect software keyboards on mobile; do not fix form actions over the keyboard or hide the focused input.

### Admin workspace

- On wide screens, use the collapsible left sidebar and main content layout.
- On phones, replace the sidebar with the fixed bottom navigation and reserve content space for it, including safe-area insets.
- Applicants and service-request tables must become usable card/list layouts or a carefully prioritized compact view on narrow widths; all actions must remain reachable without relying on horizontal scrolling.
- Settings, detail, and confirmation dialogs must adapt to short and narrow viewports.
- Dashboard charts/metrics, if present, must resize without forcing a fixed desktop width.

## 3. Screen and content edge cases

Test and handle:

- Narrow widths from approximately 320 px and up.
- Common phone widths around 360–430 px.
- Tablet portrait and landscape.
- Desktop widths from around 1024 px through large monitors.
- Short viewport heights and landscape phones.
- Browser zoom up to 200% and larger text settings.
- Long names, unbroken strings, large numbers, translated/longer labels, and multi-line error messages.
- Focused form inputs when a mobile keyboard opens.
- Operating-system safe areas on notched phones.
- Reduced-motion preferences and high-contrast settings where supported.

The page must not clip required content, cover controls with fixed navigation, or create accidental horizontal scroll except for content where a clearly accessible horizontal table scroll is an intentional fallback.

## 4. Responsive design rules

- Avoid fixed page widths and fixed heights for content sections.
- Set sensible `max-width` values for reading/form content, while allowing containers to shrink to the viewport.
- Use `min-width: 0` on flexible grid/flex children where text otherwise causes overflow.
- Let text wrap naturally; use truncation only when a clear full-detail view is available.
- Keep touch targets comfortably sized, with clear spacing between adjacent destructive actions.
- Do not hide essential content or actions solely to make a breakpoint fit.
- Keep content order and heading hierarchy consistent across screen sizes; do not visually reorder content in a way that confuses keyboard/screen-reader order.
- Use responsive Tailwind classes with a consistent layout system; avoid duplicating entire pages for mobile and desktop unless there is a clear, tested need.
- Use CSS for layout changes. Avoid JavaScript-driven remounting of the whole page when a breakpoint changes.

## 5. Performance, SSR, and accessibility

- Keep responsive behavior CSS-first to avoid hydration mismatches and layout flashes.
- Do not add a resize listener that triggers state updates on every pixel of movement; use CSS media/container queries or a debounced observer only when necessary.
- Keep visual changes smooth but modest; follow [`scroll-animation-quality-prompt.md`](./scroll-animation-quality-prompt.md) and disable nonessential movement for reduced-motion users.
- Ensure keyboard focus remains visible and is not hidden behind sticky headers or bottom navigation.
- Keep native controls and semantic landmarks; responsive layout must not remove accessible labels.
- Use responsive image sizes and reserve image space to prevent layout shift.
- Ensure dynamic text, validation errors, consent banners, and async data do not break the layout when they appear.

## 6. Validation and browser checks

Add responsive browser tests or a documented verification matrix. At minimum verify:

- [ ] Landing page at phone, tablet, desktop, and wide-desktop widths.
- [ ] Registration form at narrow width with validation errors and open select/file controls.
- [ ] Auth flow with OTP/MFA fields and dialogs at phone widths and short heights.
- [ ] Admin sidebar expanded/collapsed on desktop and bottom navigation on phone.
- [ ] Applicant/service request list actions accessible at narrow widths.
- [ ] Cookie banner/preferences panel and error messages do not cover primary controls.
- [ ] No unintended horizontal overflow at 320 px or at 200% zoom.
- [ ] No hydration mismatch, layout flash, ResizeObserver loop, or console warning.
- [ ] Keyboard navigation and visible focus are preserved after resizing and rotating.

Run the production build and relevant lint/type-check/tests. Report the actual breakpoints, the viewport matrix tested, any intentionally scrollable region, and defects that remain. Do not claim “fully responsive” based only on a desktop screenshot.
