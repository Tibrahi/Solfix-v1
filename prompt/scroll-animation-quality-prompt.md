# Implementation Prompt: High-Quality Scroll and Reveal Animations

Implement a refined, performant scroll-animation system for the Solfix frontend. Use the existing page structure and content documented in [`full-frontend.md`](./full-frontend.md), preserve the Solfix brand, and follow the target Next.js architecture in [`nextjs-fullstack-secure-migration-prompt.md`](./nextjs-fullstack-secure-migration-prompt.md).

The goal is polished motion that improves hierarchy and gives the page a deliberate feel—not animation for its own sake. Keep all content readable, accessible, and available even if JavaScript or animation support is unavailable.

## 1. Animation approach

- Use one consistent React animation library, preferably the current stable **Motion for React** package/API, for scroll-linked motion and in-view reveals. Verify the installed version's official API.
- Use CSS transitions for simple hover, focus, and color changes. Do not mix multiple animation libraries.
- Keep Server Components as the default. Isolate scroll-aware behavior into small client components/hooks rather than making the entire homepage a client component.
- Provide progressive enhancement: the static page must render with all text and images visible. Never make essential content permanently transparent or translated off-screen if animation JavaScript fails.
- Do not hijack scrolling, alter native scroll behavior, add forced scroll snapping, trap the user in pinned sections, or delay access to content while an animation completes.

## 2. Motion direction and visual character

Create a cohesive motion language suited to Solfix's practical technology-training identity:

- Calm, precise, and confident; avoid bouncy, cartoonish, or overly dramatic movement.
- Prefer opacity and small transforms (roughly 12–24 px) for reveal transitions.
- Use a consistent ease-out curve and restrained durations, generally 350–650 ms.
- Stagger related cards lightly (about 50–90 ms between items) without making long grids feel slow.
- Trigger most reveals once when an element first enters the viewport. Do not replay large sequences on every small scroll movement.
- Avoid blur-heavy effects, huge rotations, flashing, animated text scrambling, and large full-screen transitions.
- Keep motion complementary to the black/white/gray Solfix palette and restrained red accent.

Define reusable variants/tokens or a small shared reveal component so timing, distance, and reduced-motion behavior are consistent. Do not create a large generic animation framework for a handful of page sections.

## 3. Suggested page motion

Apply motion to existing sections without changing their order or copy:

### Navbar

- Keep the sticky navigation immediately usable.
- Optionally add a subtle background/border/shadow transition after the page scrolls, only if it improves contrast and does not cause layout shift.
- Keep menus responsive to input; do not animate an open menu in a way that delays keyboard focus or blocks clicks.

### Hero

- Reveal the badge, heading, body copy, and calls to action with a brief, lightly staggered entrance.
- Give the hero image a very subtle entrance or scroll-linked movement on wide screens.
- If adding parallax, keep its range small, disable it on small/touch devices and reduced-motion preferences, and never move text enough to harm readability.
- Do not delay the primary Register action behind an animation.

### Content sections

- Reveal section headings and descriptions with a short fade/vertical movement as they enter the viewport.
- Stagger curriculum, benefit, bonus, and payment cards in small groups.
- Use restrained image movement or brightness transitions on hover; retain clear keyboard-focus feedback that is not hover-dependent.
- Keep the course-price and enrollment action immediately understandable.
- Animate the footer only subtly; do not make contact links wait for an entrance sequence.

### Optional scroll progress

A thin page-progress indicator may be added only if it fits the design and can be implemented with a lightweight scroll-progress value. It must not cause reflow, obscure content, or become a distraction. Do not add a progress widget solely to claim more animation.

## 4. Accessibility and user preferences

- Respect `prefers-reduced-motion` in both CSS and the Motion configuration.
- Under reduced motion, disable parallax, large transforms, stagger delays, and scroll-linked movement. Show content immediately or use a near-instant opacity change.
- Do not disable functional feedback such as focus visibility, selected states, or clear button responses.
- Use `MotionConfig`/reduced-motion hooks or the installed library's supported equivalent; do not rely on CSS alone if JavaScript-driven scroll transforms remain active.
- Ensure that screen readers encounter content in the same logical DOM order as the visual page.
- Keep keyboard focus stable while sections animate. Never animate focused controls out from under the user.
- Avoid automatic announcements for decorative animation.
- Respect reduced-data and low-power conditions where practical by simplifying or disabling optional parallax.

## 5. Performance and layout stability

- Animate only compositor-friendly properties where practical, primarily `transform` and `opacity`; avoid repeated layout reads/writes and animations of large dimensions.
- Use in-view observation rather than custom continuous scroll listeners for simple reveal effects.
- Keep scroll-linked work bounded and throttled by the animation library's supported mechanisms.
- Avoid setting `will-change` globally or permanently; add it only when justified and remove it when animation ends.
- Use stable image aspect ratios and dimensions to prevent layout shift while images load.
- Keep animations brief and avoid a large number of simultaneous off-screen animations.
- Disable or reduce expensive motion on narrow/mobile viewports where it would harm battery life, scrolling smoothness, or usability.
- Ensure sticky navigation, anchor offsets, and smooth section links continue to work after adding motion.

## 6. Implementation constraints

- Preserve homepage section IDs, route links, text, images, form behavior, and document semantics.
- Do not hide section content using an initial opacity of zero without a robust no-JavaScript and reduced-motion fallback.
- Do not animate every paragraph or individual word; prioritize section hierarchy and card groups.
- Keep animation configuration typed and understandable. Use named variants or small helpers rather than deeply nested inline animation objects.
- Avoid re-rendering the entire page on every scroll update.
- Add dependencies only if they are required and update the correct package manifest and lockfile.
- Keep animation code separate from server-only database/auth modules.

## 7. Verification

Add focused tests or browser checks for:

- [ ] All homepage content is visible with animations disabled and before in-view effects initialize.
- [ ] Section reveals trigger at the intended viewport point and do not replay unexpectedly.
- [ ] Navigation anchors and Register links remain usable during animation.
- [ ] Reduced-motion preference removes parallax/stagger and leaves content visible.
- [ ] Mobile layouts do not overflow, shift unexpectedly, or suffer from heavy scroll-linked work.
- [ ] Keyboard focus and hover/focus styles remain clear and accessible.
- [ ] No console errors, hydration mismatches, or animation-library warnings occur.

Run the relevant formatter, lint, type-check, tests, and production build. If browser tooling is available, verify the landing page at desktop and mobile widths and with reduced motion enabled. Report the exact animations implemented, accessibility/performance choices, and checks performed.
