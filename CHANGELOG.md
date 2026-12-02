# Changelog

All notable changes to this skill are documented here.

Format: `## [version] - YYYY-MM-DD`

---

## [1.1.0] - 2026-12-02

Rebuilt from evidence gathered while building a production Elementor Pro V4 site with AI assistance (March to November 2026). Claims that are not obvious are labelled "observed (Elementor Pro 4.x, 2026)" or "unverified".

### Added
- references/classes-and-variables.md (replaces references/classes.md): class stacking and Class Manager priority (equal specificity, higher priority wins, local beats classes, snippet `!important` beats both), how to check and reorder, naming prefixes, class or local, breakpoint values inside classes, what the class parser drops, auditing usages before edits, MCP replace versus patch, variables (one value, no breakpoints, `clamp()` and rem, emitted on the kit body class, editable through MCP), role-based naming and rename cost, Variables Manager drift
- references/color-and-contrast.md: WCAG targets, choosing a palette and checking contrast in the same pass, pair tables, split brand color, per-theme accent, no opacity on text (dedicated faint token instead), merging near-identical tokens, dark pairs checked separately
- references/dark-mode-and-fouc.md: head init script at priority 1, token style block with `:root` and `[data-theme="dark"]`, toggle that stores an override only when it differs from the system, storage choice and matching keys, why panel color variables stay light, `getComputedStyle` verification
- references/custom-code.md (rewritten): locations, priority 1 to 10 within a location, default priority 1, strictly lower numbers for dependencies, tie order unverified, status and pagination, one job per snippet, run-once guards, no revision history, `!important` and its cost, what needs server-side code
- references/performance.md: missing `sizes` on V4 images, forced eager first images, throttled 3G first, image quality over score, median of three runs, loading states, third-party fonts and libraries
- references/seo-and-accessibility.md: logged-out curl per crawler, JS-built content, duplicate titles, OG image, JSON-LD and llms.txt, robots.txt and the index, heading structure (Heading widget strips span classes, split h1s), skip links and landmarks, keyboard and dialogs
- references/responsive-testing.md: resizing is not a phone test, simulators are not real devices, touch targets and safe areas, Laptop breakpoint and large-screen pitfalls, layout shift, keyboard pass
- references/mcp-workflow.md (replaces the first draft's workflow.md): sandbox page, stale reads and preview links, two backups before publishing, undo revision log, setting before code, browser automation limits, repeated AI mistakes table with what prevented each
- SKILL.md: hard rules, decision guide (where a property goes, class or variable, theme-aware color, failing snippet), mistakes and prevention table, confidence labels, task-to-reference table, expanded quality checklist
- patterns.md: absolute centering without percentage transforms, pinned scroll structure with the centering offset, theme-aware component; troubleshooting.md: class priority, dark mode, snippet, SEO, and MCP entries

### Changed
- SKILL.md frontmatter: `license` added; `version`, `elementor_pro`, `tested_with` moved under `metadata` so the frontmatter passes standard skill validation
- Class stacking: "if they set the same property, the last class wins" replaced with the Class Manager priority rule
- Dark mode: panel color variables no longer described as swapping automatically; Variables Manager holds one value, so theme-aware elements use a token class with the panel color left empty
- Numbered header pattern: the faint number now uses a faint color token at full opacity and is marked decorative, instead of 6% opacity
- Responsive: breakpoint overrides are for structure; spacing and type scale through `clamp()` tokens; px replaced with rem and tokens in examples
- "Three repeats" reframed as a tripwire for a missed class, not the threshold for creating one
- Panel reference: Attributes persistence note, transform limits, opacity warning, Heading span note, class priority, Variables Manager facts
- README: what's new, corrected breakpoint count (3 default), file tree matches the repo

### Fixed
- SKILL.md v1.0 pointed to `references/snippets.md`, which was not shipped. Snippet guidance now lives in references/custom-code.md and references/dark-mode-and-fouc.md.
- Troubleshooting: the flash-of-wrong-theme entry now names the exact setup (a head snippet at priority 1 that only sets `data-theme`) instead of explaining it through a visibility-delay snippet.

### Removed
- references/classes.md (merged into references/classes-and-variables.md)
- README: empty `examples/` folder from the file tree and the duplicate changelog section

---

## [1.0.0] — 2026-03-30

### Added
- SKILL.md: decision hierarchy, V4/V3 delta, first questions to ask, common AI mistakes, instruction format (General → Style → Interactions order), layer architecture with Structure panel naming, responsive system with clamp() guidance, dark mode (conditional on theme switcher), interactions with exact dropdown values, quality checklist
- references/panel.md: complete 3-tab panel reference (General/Style/Interactions), corrected Display and Direction field options, Variables Manager access path, clamp() in variables, Class Manager with 4 states, default 10px padding note
- references/classes.md: multiple properties per class explained, 4 states (Normal/Hover/Focus/Active), recommended starting sets, guide for how many classes and variables to create, step-by-step creation instructions, clamp() patterns
- references/patterns.md: hero section, two-column layout, image frame, step header, alternating backgrounds, centered text, horizontal divider — all using correct V4 Direction labels (Row/Column)
- references/snippets.md: organizational guide — what each snippet type does, location rules, naming conventions, what each must never contain (no implementation code)
- references/troubleshooting.md: layout, spacing, typography, dark mode, interactions, custom code
- README.md: install instructions, comparison table, contributing guide
- CHANGELOG.md
