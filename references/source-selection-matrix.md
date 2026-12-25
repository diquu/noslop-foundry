# Source selection matrix

Use this matrix to choose a balanced research set. Do not treat any provider as the universal answer.

| Need | Compare sources | What to extract | Decision criteria |
|---|---|---|---|
| Visual identity | Awwwards, SiteInspire, Godly, Behance, Dribbble, Cosmos | Composition, art direction, typography, color, imagery | Product fit, originality, usability |
| Landing page | Lapa Ninja, Land-book, One Page Love, SaaS Landing Page | Narrative, proof, CTA placement, section rhythm | Audience, conversion intent, content length |
| Product UX flows | Mobbin, Page Flows, Refero, Screenlane, UXArchive | Onboarding, search, checkout, settings, errors | Flow completeness, friction, platform fit |
| E-commerce UX | Baymard, Mobbin, live commerce products | Product detail, filters, cart, checkout | Trust, clarity, accessibility, conversion |
| Components | Existing codebase, shadcn/ui, Radix, Base UI, Ark, React Aria | Primitive behavior, variants, API | Framework fit, accessibility, maintenance |
| Enterprise UI | Carbon, Fluent, Spectrum, MUI, Ant Design, Primer | Dense data, permissions, tables, workflows | Scale, consistency, governance |
| Icons | Lucide, Phosphor, Tabler, Heroicons, Iconoir | Coverage, stroke/fill, visual tone | Consistency, license, package footprint |
| Typography | Fontshare, Google Fonts, Typewolf, Fonts In Use | Pairing, x-height, tone, language support | Readability, licensing, loading |
| Color | Realtime Colors, Huemint, Coolors, Leonardo | Semantic palette and contrast | Brand, contrast, theme support |
| Motion | Motion, GSAP, Rive, LottieFiles, CSS | Timing, choreography, feedback | Complexity, performance, reduced motion |
| Accessibility | W3C/WCAG, APG, WebAIM, A11y Project, axe | Requirements and test cases | Standards compliance, assistive tech |
| Engineering | Official framework docs, MDN, web.dev | Current APIs, recommended patterns | Authority, version match |
| Quality | Playwright, Cypress, Vitest, Storybook, Chromatic | Automated and visual checks | Existing test stack, coverage, CI |
| Performance | Lighthouse, PageSpeed, WebPageTest, Bundlephobia | Bottlenecks and budgets | Measured impact, reproducibility |
| SEO/content | Search Central, Schema.org, style guides | Metadata, structure, clarity | Search intent, accuracy, localization |

## Weighted decision score

For consequential tools, rate each candidate 1–5 and weight:
- Fit to current framework and project: 25%
- Accessibility and behavior quality: 20%
- Maintenance and documentation: 15%
- Customization and design fit: 15%
- Performance and bundle cost: 10%
- License, price, and commercial constraints: 10%
- Migration/learning cost: 5%

A high score is not an automatic instruction to install. Existing dependencies and project conventions may outweigh a small score difference.

## Research coverage rules

- A substantial project should use at least two independent visual sources and at least one UX-flow source.
- A component decision should compare the existing solution and at least one alternative; compare more when the choice is architectural.
- Validate technical claims against official documentation, not gallery sites or blog snippets.
- If a source is inaccessible, outdated, paywalled, or irrelevant, record that and use another.
- Distinguish visual inspiration, behavioral evidence, technical authority, and asset licensing. They are not interchangeable.
