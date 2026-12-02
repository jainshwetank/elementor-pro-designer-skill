# Classes and Variables: Elementor V4

How global classes and variables work in V4, how they interact, and how to change them without breaking things.

---

## The split

| Variables (Variables Manager) | Classes (Class Manager) |
|---|---|
| Hold **one value**: a color, a size, a spacing step, a font family | Hold a **combination of properties**, each of which can point at a variable |
| Changed once, update every field that references them | Applied to many elements; one edit restyles all of them |
| Examples: `color_text`, `spacing_md`, `size_h2`, `font_body` | Examples: `text-body` (family + size + weight + line height), `layout-row` (display + direction + align) |

Rules of thumb:
- Colors and spacing always go through a variable, even when used once. If the scale lacks a step, add the variable instead of typing a one-off value.
- A property combination becomes a class when it is reused on two or more elements, or clearly will be.
- Noticing the same local values three times means a class was missed. It is an audit tripwire, not the threshold for creating one.
- Font variables hold the family only (observed, Elementor Pro 4.x, 2026). Size, weight, and line height go on the type class.

---

## Classes

### Stacking: base plus modifiers

Stacking several classes on one element is the intended V4 pattern:

```
Heading "Section Label"
Classes: text-label mod-highlight
```

`text-label` sets the type scale; `mod-highlight` sets color. If they touch different properties, both apply.

### When stacked classes set the same property

Observed (Elementor Pro 4.x, 2026), confirmed in generated CSS and in Elementor's own MCP class-priority ability:

1. Every global class is emitted as `.elementor .class-name`, so all classes have **equal specificity**.
2. Conflicts are therefore decided by **Class Manager priority**, not by the order you typed the classes on the element. A class higher in the priority order (earlier in the list) overrides a lower one.
3. **Local styles** (the "local" badge) are emitted per element in a separate file that loads after the global class file, so a local value beats any class.
4. **Snippet rules with `!important`** beat both classes and local styles.

```
snippet !important  >  local style  >  higher-priority class  >  lower-priority class
```

"Last class wins" is wrong, and so is "never stack classes that share a property". Stack freely, and check priority when two stacked classes conflict.

**How to check and fix a conflict:**
- In the browser inspector, select the element and look at which `.elementor .class-name` rule is crossed out.
- Open Class Manager and look at the order. Move the class that should win above the other. Reordering is possible in Class Manager and through the Elementor MCP (the priority order itself is observed; the exact drag control may differ by version).
- Reordering affects every element where those two classes meet. Count those elements first.
- If one element needs the opposite result, use a local value instead of reordering.

### Naming system (a suggestion)

Prefixes make a class's job readable at a glance:

| Prefix | Job | Examples |
|---|---|---|
| `text-` | Type scale | `text-display`, `text-h2`, `text-body`, `text-caption`, `text-label` |
| `layout-` | Layout | `layout-column`, `layout-row`, `layout-spread`, `layout-center` |
| `ui-` | Component | `ui-card`, `ui-tag`, `ui-button` |
| `mod-` | State or modifier | `mod-highlight`, `mod-subtle`, `mod-medium` |
| `util-` | Utility | `util-hide-mobile` |

Keep the scheme. Section-specific prefixes creep in over time; prefer `ui-` component names that describe the thing, not where it sits.

Keep modifiers to the property their name promises. A color modifier that also adds a margin is a hidden side effect someone will trip over.

Type classes should not set color; modifiers do. That way a color change never silently restyles every heading size.

### Starting set

For a typical marketing or portfolio site, 15 to 30 classes is usually enough:

| Group | Count | Typical members |
|---|---|---|
| `text-` | 5 to 8 | display, h1, h2, h3, label, body, body-sm, caption |
| `layout-` | 3 to 5 | column, row, spread, center |
| `mod-` | 4 to 8 | highlight, subtle, medium weight, light weight |
| `ui-` | 2 to 6 | card, tag, button, frame |
| `util-` | 1 to 3 | hide on a breakpoint |

Type scale in rem (16px base): display 4.5 to 6rem, h1 3 to 4rem, h2 2.25 to 3rem, h3 1.5 to 2rem, body 1 to 1.125rem, caption and overline 0.75 to 0.8rem. Put the sizes in variables with `clamp()` and point the classes at them.

### Class or local?

- Class: any reused combination (type, layout pattern, card treatment, button).
- Local: instance width, flex-child settings, one-off margins, position offsets, interactions.
- Every instruction should say which properties are from the class and which are local.

### Breakpoints and states inside classes

- A class can hold different values per breakpoint and per state (Normal, Hover, Focus, Active). You cannot swap which class applies per breakpoint (observed, Elementor Pro 4.x, 2026).
- When auditing a class, check every breakpoint tab, including Laptop. Observed: a class carried a dimmed opacity at the Laptop breakpoint that was meant for small screens, so real 1280 and 1366px laptop visitors saw dim cards for months.
- After switching elements from local values to a class, clear the old local values. A stale local value overrides the class, and the class edit "does nothing".

### What the class editor does not keep

Observed once each (Elementor Pro 4.x, 2026):
- `background-image` gradients were dropped by the class parser.
- Custom easing curves (`cubic-bezier(...)`) in transitions were dropped.
- An unsupported nested selector was stored as literal custom CSS on the class.

After saving anything unusual, check the generated CSS (inspector, or the global CSS file Elementor serves) rather than trusting the panel.

---

## Changing a shared class safely

A class edit is a site-wide edit.

1. **Count usages** on the live page: `document.querySelectorAll('.mod-highlight').length`, then inspect the matches. Repeat on other pages and in header, footer, and popup templates.
2. **Ask whether every usage should change.** Observed: a color modifier was darkened so body-size text would pass contrast; the same modifier on a large display headline lost its vibrancy with no accessibility gain. Body text needs 4.5:1, large text 3:1, so one modifier used at both sizes may need two versions (`mod-highlight` and `mod-highlight-text`).
3. **If only some usages should change,** create a new modifier and apply it to those.
4. **After the change,** look at the elements you did not mean to touch.
5. **Before deleting a class,** confirm zero matches on every page and template.

### Updating classes through the Elementor MCP: replace or patch

The MCP class ability offers two update modes (from its own description, 2026): **patch** merges the properties you send into the stored ones; **replace** discards everything stored for the affected breakpoint and keeps only what you send.

- Observed: a patch that sent two longhand properties (`padding-block-start`, `row-gap`) dropped the class's stored `padding` shorthand. Three panels lost their side and bottom padding, and the agent reported "done" after checking only the new values.
- For classes with shorthand properties, use **replace** and send the **complete** declaration list for that breakpoint.
- Back up the class CSS first. After the write, diff the rendered class rule against the backup, not just the properties you changed.

---

## Variables

### What Variables Manager can and cannot do

Observed (Elementor Pro 4.x, 2026):
- **One value per variable.** No light/dark value, no mode field. Dark mode needs a CSS token layer (references/dark-mode-and-fouc.md).
- **No per-breakpoint values.** Put `clamp()` in the value instead; Variables Manager accepts custom expressions.
- Elementor emits Variables Manager values as `--name` custom properties on the site kit class (a class on `<body>`), not on `:root`. This matters when a snippet tries to redefine them (see dark mode reference).
- Variables can be created and edited through the Elementor MCP. Older advice that agents cannot edit Variables Manager is out of date.

### Spacing and type tokens: clamp() and rem

```css
/* values typed into Variables Manager */
spacing_xs:       0.5rem
spacing_sm:       clamp(0.75rem, 1.5vw, 1rem)
spacing_md:       clamp(1rem, 2.5vw, 1.5rem)
spacing_lg:       clamp(1.5rem, 4vw, 2.5rem)
spacing_section:  clamp(3rem, 6vw, 6rem)
size_h1:          clamp(2rem, 5vw, 4rem)
```

- Single value does not mean "not responsive": the clamp scales from phone to desktop on its own.
- Use rem everywhere except 1 to 2px borders. Payoff observed: because everything was in rem, one root font-size `clamp()` scaled the whole site gently on very wide screens.
- Do not clamp values that should stay fixed (border widths, small radii, icon sizes).
- If phone spacing feels wrong, change the token or pick a different step. Do not add per-breakpoint px or rem overrides on top of tokens; observed twice, they replaced working tokens and had to be removed.

### Naming

```
color_[role]     color_bg, color_surface, color_text, color_text-muted, color_text-faint, color_accent, color_border
spacing_[step]   spacing_xs ... spacing_xl, spacing_section
size_[role]      size_h1, size_body, size_content-max
font_[role]      font_heading, font_body, font_mono
```

**Name by role, not by hue or value.** Observed: a brand color changed hue but its hue-based name could not be changed; the rename was measured at 8+ files, 30+ references, plus manual re-pointing of every widget picker and Variables Manager entry, about 2 to 3 hours. Names were kept and only values changed. If you already have hue names, change values, not names.

### Variables Manager drift

If a token snippet defines theme colors and Variables Manager holds a twin of each for the panel pickers, the two drift apart. Observed repeatedly: a Variables Manager color left at white from creation, another a few shades off the CSS value, a retired color still present months later.

- After any token change, update the Variables Manager twin in the same step, or stop using panel color variables for theme-aware elements.
- During any color overhaul, list Variables Manager colors next to the snippet tokens and reconcile.
- Delete retired variables only after confirming nothing references them.

### How many

15 to 30 variables is typical: 8 to 12 colors, 5 to 8 spacing steps, 3 to 6 type sizes, 2 to 4 font families. Two variables nobody can tell apart on screen should be merged (references/color-and-contrast.md).

---

## Creating them in the panel

**Variable:** in any field that accepts one, click ƒ, then +, name it, enter the value or `clamp()`. Open the full Variables Manager from the ƒ menu (gear icon).

**Class:** Style tab, Classes field, type a name, Enter. Set properties in the panel; they now apply wherever the class is used. Switch the state tabs (Normal, Hover, Focus, Active) for state values. Manage and reorder classes in Class Manager.

**Override for one element:** change the value after applying the class. The field shows the "local" badge; the class is unchanged.
