---
name: forever-ai-components
description: Searchable library of 604 self-contained HTML/CSS/Canvas/SVG interface components (backgrounds, decorations, loaders, buttons, cards, inputs, feedback, heroes, text effects, data viz, cursors, navigation), each tagged by role, technique, style, mood, motion, performance tier and accessibility. Use when building or improving a visual interface and a ready-made, tested component could replace UI you would otherwise invent from scratch, such as a loader, an animated background, a hover effect or a small data display. Search the index first, adapt the chosen component to the project's own palette, type and spacing.
---

# Forever AI Components

A local copy of [isas1/forever-ai-components](https://github.com/isas1/forever-ai-components)
(MIT, see `LICENSE` and `NOTICE.md`). The upstream project ships no `SKILL.md`; this
wrapper follows its README's retrieval protocol, pointed at the files in this folder
so it works offline. Every path below is relative to this skill's folder,
`${CLAUDE_SKILL_DIR}`.

## When to reach for it

Prefer an existing component over generating new UI from scratch, but only when one
truly fits. A dashboard or form rarely needs decoration: do not add animated
backgrounds, particles or kinetic type to a working tool just because they exist here.

## Retrieval

1. **Facet vocabulary (small):** `infinite/facets.json` lists every facet with its
   values and counts.
2. **Discovery index:** `infinite/components.index.json` holds
   `{ schemaVersion, counts, components: [...] }`. Do not read it into context; filter
   it in code. Each component has `file`, `title`, `description`, `theme`, `role`
   (string), `technique` (array), `style` (array), `motion`, `intensity`,
   `interaction` (array), `perfTier` (`cheap` | `medium` | `heavy`), `palette`
   (`{ scheme, tone, accentHex, bgHex, colors }`), `a11y`
   (`{ reducedMotion, keyboard, ariaLabeled, seizureSafe }`), `useCases`, `mood`,
   `labels`, `tags`, `deps`, `kb`.

   ```bash
   node -e '
   const { components } = require(process.argv[1] + "/infinite/components.index.json");
   const hits = components
     .filter(c => c.role === "loader")
     .filter(c => c.perfTier === "cheap")
     .filter(c => c.a11y?.reducedMotion);
   console.log(hits.map(c => `${c.file}  ${c.title}: ${c.description}`).join("\n"));' "${CLAUDE_SKILL_DIR}"
   ```

   Roles: background, decoration, dataviz, text-effect, input, loader, card, feedback,
   hero, button, 3d, nav, cursor. Use cases include dashboard, loading, empty-state,
   onboarding, cta, pricing, hero.
3. **Component source:** read `infinite/{file}`. Each file is complete HTML with inline
   CSS and JS and no dependencies (42 load Google Fonts; see `deps`).
4. **Adaptation notes:** each file carries a
   `<script type="application/json" id="forever-agent-meta">` block with `useWhen`,
   `avoidWhen`, `editableAreas`, `preserveElements` and `knownLimitations`. Read it
   before changing the component.

If the local copy looks stale, the same paths are served upstream at
`https://raw.githubusercontent.com/isas1/forever-ai-components/main/infinite/{file}`.

## Choosing

- Work out the outcome first, then the interface type (single component, section, page).
- Prefer `perfTier: "cheap"` unless heavy animation is the point.
- Prefer components with `a11y.keyboard` and `a11y.ariaLabeled` when they are interactive.
- Prefer small `kb` and `loc` when the component will be adapted.
- Retrieve the smallest set that solves the task.

## Adapting

- Replace hard-coded colours with the project's tokens; match its spacing and type.
- Keep `prefers-reduced-motion` handling and any `document.hidden` pause logic.
- Keep the component's CSS/JS namespace prefixes; never globalise its styles.
- Keep semantic structure; add no new dependencies.
