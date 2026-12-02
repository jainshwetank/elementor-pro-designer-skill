---
name: elementor-pro-designer-skill
description: "Use this skill whenever helping someone build, design, audit, or troubleshoot a site in Elementor Pro V4, in the visual editor or through an AI tool connected to Elementor. Triggers on any mention of Elementor, Flexbox or Div block widgets, Class Manager, Variables Manager, global classes, design tokens, spacing scale, responsive breakpoints, dark mode, FOUC, Custom Code snippets, Interactions tab, page speed, SEO or accessibility of an Elementor page, phone testing, or the Elementor MCP. Always read it before giving Elementor V4 instructions: it holds V4 panel structure, class priority rules, the class versus variable split, dark mode architecture, snippet load order, safe AI editing workflow, and the mistakes AI assistants repeat."
license: MIT
metadata:
  version: "1.1.0"
  elementor_pro: "4.x"
  tested_with: "Claude Sonnet, Claude Opus"
---

# Elementor Pro V4: Visual Builder Skill

## How to use this skill

This file holds the hard rules, the decision guide, and pointers. Read the matching reference before giving detailed instructions.

| Task | Read |
|---|---|
| Panel fields, widgets, tabs | references/panel.md |
| Classes, variables, naming, spacing tokens | references/classes-and-variables.md |
| Palette, contrast, faint text | references/color-and-contrast.md |
| Light and dark theme, flash of wrong theme | references/dark-mode-and-fouc.md |
| Custom Code snippets, load order, `!important` | references/custom-code.md |
| Images, loading, PageSpeed | references/performance.md |
| Crawlers, headings, meta, landmarks, keyboard | references/seo-and-accessibility.md |
| Phones, laptops, simulators, device bugs | references/responsive-testing.md |
| Editing through the Elementor MCP, backups, verification | references/mcp-workflow.md |
| Ready-made layouts with panel instructions | references/patterns.md |
| Symptom to fix lookup | references/troubleshooting.md |

**Confidence labels.** Claims that are not obvious carry a label. "Observed (Elementor Pro 4.x, 2026)" means it was seen on a production V4 build during 2026, in generated CSS, the live page, or the editor. "Unverified" means it was inferred, or seen without confirming the cause. Elementor changes often, so check observed items on the user's install when they matter.

---

## V4 vs V3

V4 is a breaking change. Never suggest V3 patterns.

| Area | V3 | V4 |
|---|---|---|
| Primary layout widget | Container | **Flexbox** (atomic) |
| Secondary layout widget | Inner Container | **Div block** (atomic) |
| Panel tabs | Content / Style / Advanced | **General / Style / Interactions**, no Advanced tab |
| Class system | Limited | **Class Manager**: global classes with states, stackable, ordered by priority |
| Design tokens | Not native | **Variables Manager**: one value per variable |
| Interactions | Basic | Native per element, stackable, scroll-triggered |
| Body text | Text Editor | **Paragraph** (atomic) |

If you catch yourself writing "Advanced tab" or "Container widget", stop. Those are V3.

---

## First questions to ask

1. **Is there a light/dark theme switch?** If yes, every theme-aware color must come from a CSS token layer, not from a panel color field. See references/dark-mode-and-fouc.md.
2. **Is there an existing class and variable system?** If yes, get the names and reuse them before creating anything. If no, build a small one (references/classes-and-variables.md).
3. **Who applies the change: the user in the panel, or an AI tool through the Elementor MCP?** Panel users get panel instructions (format below). MCP edits follow references/mcp-workflow.md: sandbox page, two backups, verify in the editor or on the live page.
4. **For any device-only bug: which device, OS version, appearance setting, and a screenshot?** Ask before writing code.

---

## Hard rules

1. **Tokens and rem, not px.** Colors, spacing, and type sizes come from variables, even if used once. Sizes in rem; px only for 1 to 2px borders. Talk to the user in token names ("gap: spacing_md"), not pixels.
2. **Breakpoint overrides are for structure only.** Direction, wrap, order, hiding, height auto. Spacing and type scale through `clamp()` inside the variable value, because variables do not change per breakpoint.
3. **Stack classes deliberately.** Base class plus modifiers (`text-label mod-highlight`) is the intended pattern. When two stacked classes set the same property, the one higher in Class Manager priority wins, not the one added last. Local styles beat classes. Snippet `!important` beats both.
4. **Audit usages before editing a shared class or variable.** Count them on every page and template first. If only some usages should change, make a new modifier.
5. **Never reparent containers to fix layout.** Moving a container under a new parent (drag, MCP, or JavaScript DOM moves) breaks the cascade, stacking contexts, and selectors tied to the old structure. Fix in place, or duplicate and move the copy, then rebuild deliberately.
6. **Panel first, code last.** Class, variable, panel field, native widget, then Custom Code. The widget Custom CSS field stays empty.
7. **No hardcoded colors.** Not in panel fields, shadows, or snippets. With a theme switch, a hex value or a panel color variable will not follow the theme.
8. **Contrast is checked on real pairs, in both themes.** Every text token on every surface it sits on. Never fade text with opacity; use a faint color token at full opacity.
9. **Back up before every publish and every snippet edit.** Custom Code has no revision history (observed, Elementor Pro 4.x, 2026).
10. **Verify where visitors see it.** Logged out, cache purged, real device for phone claims. MCP read-backs and preview links can be stale.
11. **Simplest fix first.** Check the setting (priority, location, class order, a panel field) before rewriting code. Patch, do not rewrite working logic.
12. **Do not flag intentional design as a bug.** If something looks odd but deliberate, ask before "fixing" it.

---

## Decision guide

**Where does a property go?**

1. Existing classes can do it? Stack them.
2. A panel Style field, set LOCAL, for instance-only values (this element's width, flex-child settings, a one-off margin, its interactions).
3. A variable through the picker (ƒ): any color, spacing step, type size, font family.
4. A new global class: a combination of properties reused on two or more elements, or clearly about to be.
5. A new variable: a single value the scale is missing. Propose the token rather than typing a one-off value.
6. A native widget (Nav Menu, Form, Tabs) before custom JavaScript.
7. Custom Code, only if the panel truly cannot: theme switching, scripts, libraries, head tags. One job per snippet (references/custom-code.md).
8. Server-side code (a PHP snippets plugin), only for what a page cannot do: HTTP headers, redirects, text routes like `/llms.txt`, changing image attributes WordPress prints.

**Class or variable?**

| Put in a variable | Put in a class |
|---|---|
| One value: a color, a spacing step, a type size, a font family | A combination: family + size + weight + line height, or display + direction + gap |
| Anything that may need to change everywhere at once | Anything reused as a bundle on several elements |

**Three repeats is a tripwire, not a cutoff.** If you notice the same set of local values three times, you missed a class. Do not wait for three before creating a class you already know will be reused.

**Theme-aware color?** Leave the panel color field empty and give the element a class whose color the token snippet maps to `var(--token)`. Panel color variables keep their single light value in dark mode (observed, Elementor Pro 4.x, 2026).

**Snippet failing?** Check location, priority (1 to 10, ordered within its location, new snippets default to 1), and published status before touching code.

---

## Common AI mistakes, and what prevents each

| Mistake | Prevention |
|---|---|
| Reparenting containers to fix layout or build an overlay | Fix in place (for overlays, `position: fixed` on the existing element). Duplicate and move the copy if a new structure is needed. |
| Custom CSS on a widget, or a new global snippet for section code | Follow the decision guide. Section code goes in that section's snippet; styling goes in classes. |
| Typing px, or per-breakpoint spacing overrides | Use the spacing tokens; breakpoint overrides only for structure. |
| Claiming "last class wins" or "never stack classes" | Classes are meant to stack; conflicts resolve by Class Manager priority. Check the order. |
| Editing a shared class without counting usages | Count usages on every page and template first. |
| Panel color variables on theme-aware elements | Token snippet plus empty panel color field. |
| Fading text with opacity | Faint color token at full opacity; measure contrast. |
| Reporting "done" after checking only the new values | Diff against the backup; check what should have stayed the same. |
| Trusting an MCP read-back or preview link | Verify in the editor or a logged-out live page. |
| Rewriting code when a setting was wrong | Check priority, location, and class order first. |
| Blind fixes for device-only bugs | Ask device, OS version, appearance setting, screenshot first. |
| Flagging intentional design as a bug | Ask whether it is deliberate; check the live page. |
| Resizing a desktop browser and calling it a phone test | Real device first, simulator second, resize last. |
| Trading image sharpness for a PageSpeed score | Fix `sizes` and loading first; ask before touching image dimensions or compression. |
| Referencing the Advanced tab or the Container widget | V4 has General / Style / Interactions, and Flexbox / Div block. |
| Assuming Laptop is a default breakpoint | V4 ships Desktop, Tablet (1024px), Phone (767px). Laptop is a custom addition. |

Where each mistake came from and how it was caught: references/mcp-workflow.md.

---

## Instruction format

Give instructions in tab order: General, Style, Interactions. Use panel field names, not CSS.

```
WIDGET: Flexbox
NAME: "Hero Content"            (type this in the Structure panel)

GENERAL TAB:
  HTML Tag: Section
  ID: hero-content              [only if needed for an anchor or script]

STYLE TAB:
  Classes: layout-column              ← GLOBAL CLASS
  Layout:
    Direction: Column           ← from class layout-column
    Justify: Center             ← LOCAL
    Gap, Row: spacing_md        ← LOCAL, variable picker (ƒ)
  Spacing:
    Padding, Top/Bottom: spacing_section   ← LOCAL, variable picker
  Size:
    Min height: 90vh            ← LOCAL

INTERACTIONS TAB:
  1: Page load / Fade In / 500ms / delay 0ms
```

Labels:
- `← GLOBAL CLASS` / `← from class [name]`: set by the class, do not override locally
- `← LOCAL`: set on this element only (shows the "local" badge)
- `← NEW CLASS [name]` / `← NEW VARIABLE [name]`: create first, then apply
- `variable picker`: click ƒ in the field; never type hex or px

Always say which properties go on the class and which are local.

| CSS | Panel |
|---|---|
| "Set margin-top to auto" | Spacing > Margin > Top: auto ← LOCAL |
| "Use position: absolute" | First try Flex child > Flex Size. Else Position > Position: Absolute ← LOCAL |
| "Set display: flex" | Layout > Display: Flex ← from class or LOCAL |

---

## Layer architecture

```
Page
└── Flexbox "Section Wrap"          ← outermost, always Flexbox, semantic HTML tag
    ├── Flexbox "Section Content"
    │   ├── Flexbox "Group A"
    │   │   ├── Heading "..."
    │   │   └── Paragraph "..."
    │   └── Flexbox "Group B"
    │       └── Image "..."
    └── Div block "Divider"          ← decorative
```

- Rename every layer in the Structure panel ("Hero Wrap", not "Flexbox 3"). Names make debugging and AI edits safer.
- Nesting: 4 levels maximum.
- Space distribution: Flex child > Flex Size (grow), not fixed heights.
- Even spacing: gap on the parent. Irregular spacing: margin on that child.
- Decide structure before styling. Restructuring later means reparenting.

---

## Responsive system (summary)

Default V4 breakpoints: Desktop (base), Tablet (1024px), Phone (767px). Laptop (1366px) is optional and custom. Desktop is the base; overrides cascade down.

- Spacing and type tokens use `clamp()` and rem, so they scale without overrides.
- Overrides: structure only, set in Elementor's breakpoint settings, not in code.
- Check every breakpoint of a class, including Laptop: a value meant for small screens can reach real 1280 to 1366px laptops.
- Test on a real phone. Resizing a desktop window, or an automated browser window, misleads.

Full checklist: references/responsive-testing.md.

---

## Interactions

Tab 3 on every atomic widget. Multiple interactions stack per element.

| Field | Options |
|---|---|
| Trigger | Page load / Scroll into view |
| Effect | Fade / Slide / Scale |
| Type | In / Out |
| Direction | Up / Down / Left / Right |
| Duration, Delay | 0 / 100 / 200 / 300 / 400 / 500 / 750 / 1000 / 1250 / 1500 ms |

Above the fold: Page load. Below the fold: Scroll into view. If an entrance "feels janky" but frame rate is steady, the easing or stagger is the likely cause, not performance. Respect reduced motion in any scripted animation.

---

## Quality checklist

Before calling a section done:

- [ ] Layers named; nesting 4 levels or fewer; no containers reparented
- [ ] Widget Custom CSS fields empty; decision guide followed
- [ ] Colors, spacing, type from tokens; sizes in rem; no hardcoded hex anywhere
- [ ] Stacked classes checked for conflicts; Class Manager order intended
- [ ] Shared class edits checked against every usage
- [ ] Text contrast measured on each surface in both themes; no opacity on text
- [ ] Theme-aware elements use the token layer, panel color empty
- [ ] Breakpoint overrides structural only; Laptop and large screens checked
- [ ] Checked on a real phone, keyboard tab-through done, focus visible
- [ ] One h1, headings as headings, labels as paragraphs
- [ ] Logged-out curl shows the real content
- [ ] Backup exists; change verified in the editor or live page, cache purged
- [ ] Anything not verified is said out loud
