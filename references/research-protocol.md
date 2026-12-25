# Multi-source research protocol

## Purpose

Turn browsing into concrete design and engineering decisions. The goal is not to collect pretty screenshots or visit every URL. The goal is to avoid single-source bias and support important choices with multiple kinds of evidence.

## Before browsing
1. Inspect the codebase and write down the product, audience, task, platform, stack, constraints, and unknowns.
2. List the questions that research must answer. Examples: Which navigation model fits? What does a good checkout flow require? Which primitive supports accessible combobox behavior?
3. Read the relevant categories in resource-map.md and select candidate sources from more than one provider.

## Research passes

### Pass A — Visual direction
Choose 2–3 different sources (for example a gallery, a product-pattern library, and a real product). Look for composition, typography, color, content density, image treatment, and brand character. Capture principles, not screenshots to copy.

### Pass B — UX behavior
For important user flows, inspect 1–2 pattern libraries or live products. Follow the entire flow where possible: entry point, decisions, validation, loading, success, recovery, and exit. Note edge cases and mobile differences.

### Pass C — Tooling and implementation
Compare the current project solution with 1–2 alternatives. Verify APIs and setup in official documentation. Check version compatibility, accessibility, maintenance, licensing, pricing, bundle cost, and whether the project already solves the need.

### Pass D — Accessibility and quality
Use standards and practical guidance (W3C/WCAG, APG, WebAIM, A11y Project) to form requirements. Select tests that can actually be run in the current environment.

## Evidence note template

For each source actually consulted, record:
- Source name and exact URL.
- Date checked if freshness matters.
- What was observed (specific, not "looks good").
- Transferable principle.
- What should not be copied.
- Decision this evidence changes.
- Confidence: high / medium / low.

## Synthesis

1. Compare similarities and differences across sources.
2. Separate recurring conventions from one-off visual trends.
3. Resolve conflicts using product goals, user needs, accessibility, and technical constraints.
4. Make one coherent direction; do not mash unrelated references together.
5. Keep a short rationale for meaningful decisions.

## Anti-patterns
- Opening one gallery and treating it as the design brief.
- Copying a screenshot without understanding its content or behavior.
- Treating a component marketing page as proof of accessibility.
- Using a blog post as the authority for a current API.
- Choosing tools because they are trendy or familiar.
- Claiming research was performed when links were only listed.
- Researching endlessly instead of making and testing a decision.
