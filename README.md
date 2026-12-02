# elementor-pro-designer-skill

**A Claude skill for designing in the Elementor Pro V4 visual editor.**

Most Elementor skills for Claude are written for PHP developers building addons. This one is for designers and builders working in the visual panel, and for anyone letting an AI tool edit an Elementor site.

---

## What it does

Gives Claude accurate, panel-first knowledge of Elementor Pro V4 so it can:

- Give instructions using V4 panel field names, in tab order, with class versus local values labelled
- Follow the decision guide: classes, panel settings, variables, native widgets, then code
- Stack classes correctly and resolve conflicts through Class Manager priority
- Split work between variables (single values, `clamp()` tokens) and classes (property combinations)
- Choose and check a palette for contrast in both themes
- Set up dark mode without a flash of the wrong theme
- Organize Custom Code snippets so load order and `!important` do not bite
- Speed up V4 pages without trading image quality
- Check SEO, crawler readability, and accessibility of an Elementor page
- Test responsiveness on real devices instead of resized browsers
- Edit through the Elementor MCP safely: sandbox, backups, verification
- Avoid the mistakes AI assistants repeat on Elementor builds

---

## What's new in v1.1

v1.1 was rebuilt from evidence gathered on a production Elementor Pro V4 build made with AI assistance (March to November 2026). Non-obvious claims carry a confidence label: "observed (Elementor Pro 4.x, 2026)" or "unverified".

- **Class priority, corrected.** v1.0 said "the last class wins". Classes have equal specificity in V4, so conflicts resolve by Class Manager priority; local styles beat classes; snippet `!important` beats both.
- **Classes vs variables.** What goes in each, spacing and type tokens with `clamp()` and rem, breakpoint overrides for structure only, rename cost, and Variables Manager drift.
- **Color and contrast.** Choosing a palette with contrast checked together, no opacity on text, merging near-identical tokens, dark pairs checked separately.
- **Dark mode and FOUC, with code.** Head init at priority 1, a token style block, a toggle that respects the system theme, and why panel color variables stay light in dark mode.
- **Custom Code.** Priority 1 to 10 within a location, default priority 1, dependencies, run-once guards, no revision history, and the cost of `!important`.
- **Performance, SEO and accessibility, responsive testing.** Missing `sizes` on V4 images, forced eager images, crawler audits with curl, heading pitfalls, skip links, real-device testing.
- **MCP workflow.** Sandbox page, stale reads, two backups before publishing, and a table of repeated AI mistakes with what prevents each.
- **SKILL.md is leaner,** with hard rules and a decision guide; detail moved into references.

Full details in [CHANGELOG.md](CHANGELOG.md).

---

## What's different from other Elementor skills

| | peixotorms/elementor-* | this skill |
|---|---|---|
| Target | PHP developer building addons | Designer using the visual editor, or an AI tool editing through MCP |
| Covers | Widget_Base API, hooks, PHP | Panel, classes, variables, dark mode, snippets, testing, safe AI editing |
| Design intent | None | Panel-first, token-first, contrast-checked |
| V4 specifics | Partial | V4 throughout, no V3 patterns |

---

## Install

### Claude.ai (upload)
1. Download `elementor-pro-designer-skill.skill` from [Releases](../../releases)
2. In Claude.ai, start a new chat
3. Upload the `.skill` file
4. Start building

### Claude Code (CLI)
```bash
claude plugin marketplace add [your-github-username]/elementor-pro-designer-skill
claude plugin install elementor-pro-designer-skill
```

### skillfish
```bash
npx skillfish add [your-github-username]/elementor-pro-designer-skill
```

---

## File structure

```
elementor-pro-designer-skill/
├── SKILL.md                         Hard rules, decision guide, V4/V3 delta, AI mistakes, instruction format
├── CHANGELOG.md
├── LICENSE
└── references/
    ├── panel.md                     Panel tabs and fields, widgets, Variables Manager, Class Manager
    ├── classes-and-variables.md     Class stacking and priority, naming, tokens, clamp(), drift, MCP class edits
    ├── color-and-contrast.md        Palette, WCAG ratios, faint text, merging tokens, dark pairs
    ├── dark-mode-and-fouc.md        Theme init, tokens, toggle, panel colors, verification
    ├── custom-code.md               Locations, priority, organization, guards, backups, !important
    ├── performance.md               Image sizes, eager images, slow-line testing, PageSpeed
    ├── seo-and-accessibility.md     Crawler audits, head tags, robots, headings, landmarks, keyboard
    ├── responsive-testing.md        Breakpoints, real devices, safe areas, laptop and large screens
    ├── mcp-workflow.md              Safe AI editing, stale reads, backups, repeated AI mistakes
    ├── patterns.md                  Layout patterns with panel instructions
    └── troubleshooting.md           Symptom to fix lookup
```

---

## Compatibility

- Elementor Pro 4.x
- WordPress 6.x
- Tested with Claude Sonnet and Claude Opus (claude.ai and Claude Code)

Items marked "observed" were seen on a production V4 build during 2026. Elementor changes often; if something no longer matches your install, please open an issue.

---

## Contributing

Issues and PRs welcome. Most useful contributions:

- Corrections to anything marked "observed" or "unverified" that your install does differently
- Additional layout patterns from production builds
- New troubleshooting entries (real problems you hit)
- Version-specific notes when Elementor Pro updates change behavior

---

## License

MIT
