# Prompt: Write Readable, Expanded, Multi-line Code

Use this prompt when creating or editing code in the Solfix project. Write ordinary, maintainable source code with clear line breaks and indentation. Do not compress implementation into inline snippets, one-line functions, minified expressions, or dense JSX.

The project target is Next.js App Router with TypeScript, Tailwind CSS, Neon/PostgreSQL, Drizzle, and Better Auth. Follow the repository's existing conventions and formatter first. If a convention is missing, use the standard formatting defaults of the installed language tools rather than inventing a unique layout.

## Core formatting rules

1. **Use expanded multi-line formatting.** Put each logical statement, branch, state update, and meaningful operation on its own line. Break long expressions at logical boundaries.
2. **Do not minify or compress code.** Never use one-line functions, long chained statements, dense nested ternaries, multiple unrelated statements on one line, or compressed object/array literals.
3. **Use consistent indentation.** Follow the repo formatter. If none exists, use two spaces for JavaScript/TypeScript/JSX/TSX and keep indentation consistent within each file.
4. **Use standard brace placement.** For JavaScript and TypeScript, use the conventional same-line opening brace style used by Prettier and common Next.js projects. Do not create a custom “brace breaking” convention.
5. **Format long calls and objects vertically.** For multi-property objects, long function calls, imports with many names, and complex arrays, place items on separate lines with trailing commas where the formatter expects them.
6. **Keep one expression understandable at a time.** Extract non-trivial conditions, transformations, and calculations into clearly named variables or small helper functions.
7. **Avoid deeply nested control flow.** Use guard clauses, named helpers, and clear branches. Do not trade clarity for fewer lines.
8. **Do not write source files as chat-only inline code.** Make the actual change in the correct project file. When an explanation or example is needed, use a fenced code block with the correct language label.
9. **Do not add comments that merely repeat the code.** Add a short comment only when it explains a non-obvious decision or constraint.
10. **Do not reformat unrelated files.** Keep changes scoped to the requested feature and format the files you touch.

## TypeScript and React

- Keep types explicit where inference is not clear. Avoid `any`, unsafe casts, and opaque generic types.
- Keep imports grouped and formatted consistently. Remove unused imports.
- Prefer named components and helpers that make responsibilities clear.
- Keep React components focused. Extract reusable or lengthy UI sections when doing so improves readability, but do not create abstractions that only add indirection.
- For JSX with multiple props or substantial content, put each prop on its own line and use readable nested indentation.
- Avoid large single-line JSX trees, deeply nested inline callbacks, and nested conditional expressions. Move complex event behavior into named handlers.
- Keep client components small and use `"use client"` only where browser interaction requires it.
- Put server-only database, auth, and secret-handling code in server modules; do not hide those boundaries in a large component.
- Use semantic HTML and accessible names while keeping markup easy to scan.

Example of preferred expanded formatting:

```tsx
export function SubmitButton({
  isSubmitting,
  label,
}: {
  isSubmitting: boolean;
  label: string;
}) {
  return (
    <button
      type="submit"
      disabled={isSubmitting}
      className="w-full rounded-lg px-4 py-3 font-semibold"
    >
      {isSubmitting ? "Submitting..." : label}
    </button>
  );
}
```

Do not compress the same component into a one-line function or place all JSX, props, and conditional behavior on one line.

## Long content and structured data

- Keep repeated content in readable typed arrays or objects rather than duplicating dense markup.
- Format one structured record per block and one field per line when a record has multiple fields.
- Keep user-facing copy in sensible source locations; do not create an unmaintainable one-line content map.
- Avoid embedding large base64 images, generated minified assets, or opaque serialized data directly into application code.
- If a URL or string is long, preserve its exact value while wrapping the source representation in a formatter-compatible way.

## CSS and Tailwind

- Prefer existing Tailwind tokens and project design-system utilities.
- Keep class lists readable. If a class list becomes very long, use the project's established class composition helper or split the component; do not introduce a custom abstraction just for line wrapping.
- Use multi-line CSS rules when writing CSS; keep selectors, declarations, and media queries clearly separated.
- Do not add one-off arbitrary styling values if an existing design token applies.

## Tests and configuration

- Write tests with one clear setup/action/assertion flow per case.
- Use descriptive test names and avoid cramming multiple assertions or operations into opaque one-liners.
- Keep configuration files valid and formatter-compliant; do not hand-compress JSON.
- Prefer the project's existing formatter and lint scripts. Do not add a new formatter or formatting dependency unless the project has no standard and the task requires one.

## Before finishing

- Run the existing formatter on only the changed files when available.
- Run the smallest relevant lint, type-check, and test commands.
- Review the diff for accidental broad reformatting, unused code, long compressed lines, and unrelated changes.
- Keep the final explanation concise; describe what changed and which checks passed.
