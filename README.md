# Design skills for Claude

One Claude Code plugin marketplace holding the design, UI/UX, brand, motion,
3D and generative-art skills I use, gathered from 12 open-source repos. Adding it once to a
claude.ai account makes the skills load in every repo and every session (cloud,
terminal and Cowork), with no files to copy into each project.

## Install

**Account-wide (every repo, cloud sessions included):** open
[claude.ai/customize/plugins](https://claude.ai/customize/plugins), add this
repository as a marketplace, then enable the plugins you want.

**One machine, from a terminal:**

```bash
claude plugin marketplace add aristhegf/claude-skills
claude plugin install taste-skill@design-skills   # repeat per plugin
```

## Plugins

| Plugin | Skills | Upstream |
|---|---|---|
| `taste-skill` | design-taste-frontend | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `ui-ux-pro-max` | ui-ux-pro-max, design, design-system, ui-styling, brand, banner-design, slides | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `tastemaker` | tastemaker | [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) |
| `dembrandt` | 45 UX and design-system skills | [dembrandt/dembrandt-skills](https://github.com/dembrandt/dembrandt-skills) |
| `brand-identity` | brand-identity | [fatihaydost/brand-identity-skill](https://github.com/fatihaydost/brand-identity-skill) |
| `styleseed` | styleseed | [bitjaru/styleseed](https://github.com/bitjaru/styleseed) |
| `genjutsu` | genjutsu cast, paint, bunshin | [AThevon/genjutsu](https://github.com/AThevon/genjutsu) |
| `motion-graphics` | 15 motion-graphics skills | [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) |
| `open-3d` | 8 three.js and animated-web skills | [Moh4696/open-3d-skills](https://github.com/Moh4696/open-3d-skills) |
| `code-painting` | code-painting | [cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) |
| `genart` | genart | [camilleroux/genart-skill](https://github.com/camilleroux/genart-skill) |
| `forever-ai-components` | forever-ai-components | [isas1/forever-ai-components](https://github.com/isas1/forever-ai-components) |

Each plugin keeps its upstream MIT licence in its folder.

## Changes from upstream

- **dembrandt:** the skills only. Upstream also starts an MCP server
  (`npx dembrandt mcp`) in every session; it is left out. The `extract-design`
  skill documents the `dembrandt` CLI as the alternative.
- **code-painting:** upstream is `claude-drawing` with the skill name `claude绘图`.
  Plugin names may not start with `claude-`, so both are renamed. The 156 MB of
  rendered example images are left out; the example scripts and docs remain.
- **forever-ai-components:** upstream has no `SKILL.md`. This one is a wrapper
  written for this repo that searches the bundled component index offline.
- **genjutsu, taste-skill, ui-ux-pro-max, styleseed:** laid out the way each
  upstream plugin is, so their internal paths keep working.

## Updating

Pull the upstream repos and copy their skill folders over the matching
`plugins/<name>/` folders, keeping the changes above.
