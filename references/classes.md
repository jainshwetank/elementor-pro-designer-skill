# Class & Variable System — Elementor V4

---

## How Classes Work in V4

A class is a reusable set of Style tab properties applied to multiple elements. Classes are created in Class Manager and applied via the Classes field at the top of the Style tab.

**One class can hold many properties, and each property can reference a variable.**

Example — `t-body` class might contain:
- Typography > Font family: `var(--font_body)`
- Typography > Font size: `var(--size_body)` or `clamp(1rem, 2vw, 1.125rem)`
- Typography > Font weight: 400
- Typography > Line height: 1.55
- Typography > Text color: `var(--color_text-primary)`

Applying `t-body` to a Paragraph sets all five properties at once. To change the body font globally, update the variable — every element using `t-body` updates automatically.

**Four states per class:**
Every class has four state tabs in Class Manager: Normal / Hover / Focus / Active.
- Normal: default appearance
- Hover: on mouse over (most commonly used beyond Normal)
- Focus: keyboard focus (important for accessibility)
- Active: pressed/active state

Set states only as needed. Leave states empty if no change is required.

**Stacking classes:**
Multiple classes can be applied to one element, separated by spaces. They combine — if they set different properties, both apply. If they set the same property, the last class wins.

```
Heading "Step Label"
Classes: t-overline is-accent is-medium
```
This applies: font scale (from `t-overline`) + color accent (from `is-accent`) + weight 500 (from `is-medium`).

---

## Naming Convention

| Prefix | Category | Examples |
|---|---|---|
| `t-` | Typography | `t-h1`, `t-h2`, `t-body`, `t-caption`, `t-overline` |
| `l-` | Layout | `l-stack`, `l-row`, `l-row-between`, `l-center` |
| `c-` | Component | `c-card`, `c-tag`, `c-nav-link` |
| `is-` | Modifier / state | `is-accent`, `is-muted`, `is-border` |
| `u-` | Utility | `u-hide-phone`, `u-hide-tablet` |

---

## How Many Classes to Create

**Start small. Add only what you need.**

For a typical portfolio or landing site, a working system needs approximately:

| Category | Count | Rationale |
|---|---|---|
| Typography (t-) | 5–8 | display, h1, h2, h3, overline, body, body-sm, caption |
| Layout (l-) | 3–5 | stack, row, row-between, center, grid |
| Modifiers (is-) | 4–8 | accent color, muted, border, medium weight, light weight |
| Components (c-) | 2–6 | card, tag, button, nav item (grow as needed) |
| Utilities (u-) | 2–4 | hide-phone, hide-tablet |

**Total: 16–31 classes for a complete site.**

Signs you have too many classes: you have classes that are only used once, classes whose names don't clearly describe what they do, or classes that overlap significantly with others.

Signs you need more classes: you find yourself applying the same combination of local values repeatedly on different elements.

---

## Recommended Typography Classes

Each class sets multiple properties via variables. Adapt values to your type scale.

| Class | Sets | Typical values |
|---|---|---|
| `t-display` | font-family, size, weight, line-height | 72–96px, weight 200–300, lh 1.0 |
| `t-h1` | font-family, size, weight, line-height | 48–64px, weight 400–500, lh 1.1 |
| `t-h2` | font-family, size, weight, line-height | 36–48px, weight 400–500, lh 1.2 |
| `t-h3` | font-family, size, weight, line-height | 24–32px, weight 400–500, lh 1.3 |
| `t-overline` | font-family, size, weight, letter-spacing | 11–13px, weight 500–600, ls 0.1em |
| `t-body` | font-family, size, weight, line-height | 16–18px, weight 400, lh 1.55 |
| `t-body-sm` | font-family, size, weight, line-height | 14–15px, weight 400, lh 1.5 |
| `t-caption` | font-family, size, weight, line-height | 11–13px, weight 400, lh 1.4 |

Typography classes do **not** set color — use `is-` modifier classes for that.

---

## Recommended Layout Classes

| Class | Properties |
|---|---|
| `l-stack` | Display: Flex, Direction: Column, Align items: stretch |
| `l-row` | Display: Flex, Direction: Row, Align items: center |
| `l-row-between` | Display: Flex, Direction: Row, Justify: space-between, Align: center |
| `l-center` | Display: Flex, Justify: center, Align: center |

---

## Recommended Modifier Classes

Each modifier class sets a single property so it can stack cleanly with others.

| Class | Property | Value |
|---|---|---|
| `is-accent` | Text color | `var(--color_accent)` |
| `is-muted` | Text color | `var(--color_text-tertiary)` |
| `is-primary` | Text color | `var(--color_text-primary)` |
| `is-medium` | Font weight | 500 |
| `is-light` | Font weight | 300 |
| `is-border` | Border | 1px solid `var(--color_border)` |

---

## Variable System

### How Many Variables to Create

For a typical site, aim for 15–25 variables total. More than that becomes hard to maintain.

| Category | Count | Examples |
|---|---|---|
| Colors | 8–12 | bg-primary, bg-secondary, text-primary, text-secondary, text-tertiary, accent, accent-light, border |
| Spacing | 5–7 | spacing_xs, sm, md, lg, xl, section-pad, page-pad |
| Typography | 3–5 | font_heading, font_body, font_mono + 1–2 size variables |

**Signs you have too many variables:** you have variables that are only used in one place, or variables whose values are identical.

### Naming Convention

Use underscores as separators. Elementor stores them with `--` prefix in CSS.

```
color_[role]        color_bg-primary, color_text-secondary, color_accent
spacing_[size]      spacing_xs, spacing_sm, spacing_md, spacing_lg, spacing_xl
font_[role]         font_heading, font_body, font_mono
size_[name]         size_section-pad, size_max-width
```

In panel fields: use the variable picker (ƒ icon).
In Custom Code snippets: `var(--color_accent)` — note the `--` prefix.

### Using clamp() for Fluid Responsiveness

Enter clamp expressions directly as variable values in Variables Manager. This handles responsiveness without per-breakpoint panel overrides.

```css
/* Syntax: clamp(minimum, preferred, maximum) */

/* Font sizes */
--font_h1:       clamp(2rem, 5vw, 4rem)
--font_body:     clamp(1rem, 2vw, 1.125rem)

/* Spacing */
--spacing_section: clamp(3rem, 8vw, 7rem)
--spacing_md:      clamp(1rem, 3vw, 1.5rem)
```

Use clamp for: all font sizes, section padding top/bottom, gap values between major layout elements.
Do not use clamp for: pixel-precise values that should not scale (border widths, icon sizes, border radii).

---

## How to Create a Variable

1. In any Style tab field that accepts a variable (color, size, spacing), click the **ƒ** icon
2. Click the **+** button to create a new variable
3. Name it (underscore convention), enter the value or clamp expression
4. The variable is now available globally across all elements via the ƒ picker
5. To edit all variables: ƒ icon → **gear icon** (⚙) to open full Variables Manager

## How to Create a Class

1. Style tab → Classes field at the top
2. Type a new class name (follow prefix convention: `t-`, `l-`, `is-`, `c-`, `u-`)
3. Press Enter to create it — it now exists in Class Manager
4. Set properties in the panel (Layout, Spacing, Size, Typography, Background, Border)
5. These properties are now global — applied to every element that uses this class
6. Switch between Normal / Hover / Focus / Active state tabs to define state variations
7. To edit later: Classes field → "Manage Classes" link, or via Elementor site settings

**To override a class property for one element only:** change the value in the panel after applying the class. It shows a "local" badge — the class itself is not modified.
