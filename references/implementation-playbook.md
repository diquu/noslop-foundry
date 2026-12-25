# Implementation playbook

## Start with the existing system
Inspect package manifest, lockfile, entry points, routes, styles, tokens, assets, components, and scripts. Identify installed dependencies and conventions. Do not replace a working stack just because another tool is fashionable.

## Component decision tree
1. Does an existing project component meet the need? Use it.
2. Is behavior complex and accessibility-sensitive (dialog, menu, combobox, popover, tabs)? Prefer a mature accessible primitive such as Radix, Base UI, Ark UI, React Aria, or the framework equivalent.
3. Does the project need ready-to-use styled components? Consider its existing library or shadcn/ui if compatible.
4. Is the UI highly custom? Use headless primitives plus project tokens.
5. Is it a small one-off element? Build it simply instead of adding a dependency.

Check framework compatibility, official docs, maintenance, accessibility, bundle impact, theming, licensing, and overlap before adding packages.

## React and Next.js
- Follow routing and server/client component conventions.
- Keep client components as small as practical.
- Use semantic HTML and controlled state only when needed.
- Avoid effects for values that can be derived during render.
- Align loading/error boundaries with route and data boundaries.
- Avoid unnecessary client JavaScript for static content.

## Tailwind and CSS
- Reuse existing config and token conventions.
- Prefer semantic tokens over repeated arbitrary values.
- Use responsive variants for real layout changes.
- Use CSS variables for themeable values.
- Provide :focus-visible styles and visible keyboard focus.
- Respect prefers-reduced-motion.
- Avoid one-off overrides that undermine the design system.

## Icons
Use one installed icon family. Keep dimensions and stroke weight consistent. Do not use icons instead of labels when meaning is ambiguous. Icon-only buttons need accessible names and adequate hit areas. Avoid mixing emoji, raster icons, and multiple SVG families.

## Motion
- Use CSS transitions for simple state changes.
- Animate opacity and transform where possible.
- Avoid continuously animating layout properties.
- Respect reduced motion and avoid scroll hijacking.
- Keep motion subtle and do not delay task completion.
- Provide immediate action feedback.

## Forms
- Every field has a persistent label.
- Associate help text and validation messages with fields.
- Errors explain how to fix the problem.
- Preserve user input after recoverable errors.
- Submit buttons communicate loading and disabled states.
- Never rely on color alone for validity.

## Responsive layout
Test representative widths and check navigation, content order, tables/charts, touch targets, long text/translations, dialogs/drawers/popovers, sticky elements, and horizontal overflow. Breakpoints should respond to content pressure, not device labels alone.

## Performance
Prefer native browser features and existing dependencies. Avoid loading full animation libraries for one interaction. Use optimized image dimensions/formats, lazy-load non-critical media, prevent layout shifts, and measure before speculative micro-optimization.

## Verification
Run actual project scripts: lint, typecheck, unit tests, production build, browser tests, and visual inspection as available. Report exactly what ran and what did not.
