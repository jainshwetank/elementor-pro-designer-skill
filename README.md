# elementor-pro-designer-skill

**A Claude skill for designing in the Elementor Pro V4 visual editor.**

Every existing Elementor skill for Claude is written for PHP developers building addons. This one is for designers and builders working in the visual panel — the actual Elementor interface most people use every day.

---

## What it does

Gives Claude accurate, panel-first knowledge of Elementor Pro V4 so it can:

- Give instructions using correct V4 panel field names (not CSS properties)
- Follow the decision hierarchy: classes → panel settings → variables → code
- Avoid the common AI mistakes that produce unmaintainable builds
- Set up dark mode correctly using `[data-theme]` CSS variable swaps
- Configure responsive behavior at all 4 V4 breakpoints
- Build staggered scroll animations using the native Interactions tab
- Troubleshoot layout, spacing, typography, and dark mode problems

---

## What's different from other Elementor skills

| | peixotorms/elementor-* | this skill |
|---|---|---|
| Target | PHP developer building addons | Designer using the visual editor |
| Covers | Widget_Base API, hooks, PHP | Panel tabs, classes, variables, patterns |
| Design intent | None | Panel-first, class-first, anti-hardcode |
| V4 specifics | Partial | Complete — no V3 contamination |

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
├── SKILL.md                     — Main skill: decision hierarchy, V4/V3 delta, common AI mistakes
├── references/
│   ├── panel.md                 — Full panel tab/field reference, widget list, Class Manager, Variables Manager
│   ├── patterns.md              — Reusable layout patterns with complete panel instructions
│   └── troubleshooting.md      — Common problems and fixes
└── examples/
    └── (golden examples — coming in v1.1)
```

---

## Compatibility

- Elementor Pro 4.x
- WordPress 6.x
- Tested with Claude Sonnet (claude.ai and Claude Code)

---

## Contributing

Issues and PRs welcome. Most useful contributions:

- Additional layout patterns from production builds
- New troubleshooting entries (real problems you hit)
- Version-specific notes when Elementor Pro updates break behavior
- Golden examples (complete sections with panel instructions)

---

## Changelog

### v1.0.0
- Initial release
- Panel reference (all 3 tabs, all fields)
- V4 vs V3 delta table
- Common AI mistakes section
- Decision hierarchy
- Layout patterns: hero, two-column, frame, step header, staggered entrance
- Troubleshooting: layout, spacing, typography, dark mode, interactions, custom code
- Responsive system documentation

---

## License

MIT
