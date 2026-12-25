# Frontend toolbox

This is a decision guide, not a mandate to install packages. Verify current APIs and versions in official docs.

## Framework-aware defaults

- React / Next.js: follow server/client component boundaries, route conventions, and existing project structure. Prefer small client islands and server rendering where appropriate.
- Vue / Nuxt: use Vue-native components and composables; do not import React UI libraries into a Vue app.
- Svelte / SvelteKit: use Svelte-native components, stores/state, and transitions.
- Astro: keep content/static pages lightweight and hydrate only interactive islands.
- Angular: follow standalone/component, DI, forms, and routing conventions already in the project.
- Vanilla HTML/CSS/JS: prefer platform primitives and small focused utilities over a framework migration.

## Component and accessibility primitives

Compare existing components with Radix, Base UI, Ark UI, React Aria, Headless UI, and framework-native alternatives. Choose based on the exact widget and framework. For dialogs, menus, comboboxes, tabs, popovers, and date pickers, keyboard and screen-reader behavior are critical.

## Styled component systems

Possible options include shadcn/ui, Mantine, Chakra, HeroUI, MUI, Ant Design, PrimeReact, Carbon, Spectrum, Fluent, and Bootstrap. Avoid installing two full systems for the same application. Use enterprise systems when their conventions and dense workflow support are valuable; use headless primitives when bespoke brand styling is important.

## Forms and validation

Possible tools: native form controls, React Hook Form, TanStack Form, Formik, Zod, Valibot. Keep labels persistent, validation actionable, errors associated with fields, and user input preserved after recoverable errors. Select based on framework and existing validation architecture.

## Tables and data grids

Possible tools: native table, TanStack Table, AG Grid, Handsontable. Decide based on sorting, filtering, grouping, virtualization, editing, keyboard navigation, export, dataset size, and licensing. Do not use a chart when a table is the clearest representation.

## Charts

Possible tools: Recharts, Nivo, ECharts, Chart.js, D3, Visx, Vega, Plotly, Highcharts. Prefer simpler declarative charts for common cases; use lower-level visualization when custom encoding or interaction justifies it. Include labels, units, accessible summaries, empty states, and responsive behavior.

## Icons and assets

Choose one icon family with consistent optical weight and license. Prefer project-installed icons. Use icon-only buttons only with accessible names and adequate hit targets. Use licensed, user-provided, or original assets; document attribution requirements.

## Motion

CSS transitions for simple state changes. Motion/React for common React choreography, GSAP for complex timelines, Rive/Lottie for authored vector animation, Three.js/Spline for meaningful 3D. Never add a large runtime for a tiny hover effect. Respect reduced motion.

## Testing and verification

- Unit/component: Vitest or Jest with Testing Library.
- Browser/E2E: Playwright or Cypress.
- Visual regression: Chromatic, Percy, Applitools, or project-native screenshots.
- Accessibility: axe-core, Pa11y, manual keyboard and screen-reader checks.
- Performance: Lighthouse, PageSpeed Insights, WebPageTest, bundle analysis.

Use the project's current test stack where possible. A tool's presence does not replace manual review.

## Engineering quality

- TypeScript where project conventions support it.
- Semantic HTML before ARIA; add ARIA only when native semantics are insufficient.
- Design tokens via CSS variables or the project's token mechanism.
- Responsive images, explicit dimensions, modern formats, and lazy loading below the fold.
- Route-level loading/error boundaries and clear async feedback.
- SEO metadata, canonical URLs, Open Graph, and structured data when relevant.
- Respect privacy, consent, and data minimization for analytics and session replay.
