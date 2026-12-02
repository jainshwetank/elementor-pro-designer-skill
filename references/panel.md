# Panel Reference: Elementor V4

## Widget panel: 3 tabs

Every atomic widget in V4 has three tabs: **General**, **Style**, **Interactions**. There is no Advanced tab.

---

### Tab 1: General

- **HTML Tag**: Div / Section / Header / Footer / Main / Article / Nav / Aside. Use semantic tags on structural Flexboxes; set label-like headings (overlines, eyebrows) to a paragraph tag where the widget allows.
- **Link**: (+) to add
- **ID**: for anchors or script hooks; leave blank otherwise
- **Attributes**: (+) to add custom attributes such as `aria-label` or `data-*`. Observed (Elementor Pro 4.x, 2026): attributes set here did not always persist on some widgets (Heading in particular). If a script or accessibility depends on an attribute, confirm it on the live page; an ID or your own markup is a more reliable hook.
- **Display Conditions**: Pro; show or hide by role, URL, date, and more

---

### Tab 2: Style

Top to bottom as in the panel.

**Classes**
Type a class name to apply it from Class Manager. Classes stack. When two set the same property, the one higher in Class Manager priority wins, not the one typed last (observed, Elementor Pro 4.x, 2026). A "local" badge means an instance value, which beats any class. See references/classes-and-variables.md.

**Layout**
- Display: Block / Flex (default) / In-blk / None / Inline-flex
- Direction (Flex): Row (default) / Column / Row reversed / Column reversed (arrow icons)
- Justify content, Align items, Wrap
- Gap: Column and Row, link toggle. Use spacing variables (ƒ).

Flex child (inside a Flex parent): Align self, Order, Flex Size (Fill space / Fit content / Fixed / Custom grow, shrink, basis).

**Spacing**
- Margin and Padding: T / R / B / L, link toggle, units px / % / vw / vh / em / rem, or a variable (ƒ)
- Some V4 widgets ship with default padding (v1.0 noted 10px). Set padding explicitly when it matters.

**Size**
- Width, Height, Min and Max width and height; units px / % / vw / vh / em / rem
- Overflow: visible / hidden / auto / scroll (hidden on any ancestor breaks sticky)
- Show more: Aspect Ratio, Object fit

**Position**
- Position: default / relative / absolute / fixed / sticky
- Inset when non-default; Z-index; Anchor offset (sticky)

**Typography**
- Font family (use a font variable), weight, size (use a size variable with `clamp()`), align, color
- Show more: line height, letter spacing, word spacing, columns, decoration, transform, direction, style, stroke
- For theme-aware text, leave color empty and let a class mapped in the token snippet set it (references/dark-mode-and-fouc.md)

**Background**
- Color (variable or empty for theme-aware elements), Overlay (+) for gradients or images, Clipping

**Border**
- Width, Color (variable), Type, Radius

**Effects**
- Blend mode
- **Opacity**: do not use on text to make it faint. It hides contrast failures from color-only audits (references/color-and-contrast.md). Fine for whole-element states.
- Box shadow (+): use a per-theme shadow token if the site has dark mode
- Transform (+): rotate, scale, translate, skew
- Transitions (+), Filters (+), Backdrop filters (+)

Transform notes (observed, Elementor Pro 4.x, 2026):
- **Translate takes length values only.** Percentage moves such as `translate(-50%, -50%)` cannot be set in the panel. For centering use the inset-and-flex pattern (references/patterns.md); for percentage motion, use a script.
- **Rotate Z** is flat 2D rotation, which is almost always what you want. Rotate X and Y are 3D tilts and barely show without perspective on the parent.
- Backdrop filters are expensive; use on few elements.

**Custom CSS**
Code editor at the bottom of the Style tab. **Leave it empty.** Use classes, variables, and panel fields.

---

### Tab 3: Interactions

(+) to add; multiple interactions stack on one element.

- Trigger: Page load / Scroll into view
- Effect: Fade / Slide / Scale
- Type: In / Out
- Direction: Up / Down / Left / Right
- Duration and Delay: 0 / 100 / 200 / 300 / 400 / 500 / 750 / 1000 / 1250 / 1500 ms
- Preview ▶, Delete ✕

Interactions are per-element (local) settings.

---

## Atomic widgets (V4: use these)

| Widget | Purpose | Replaces (V3) |
|---|---|---|
| Flexbox | Flex layout container | Container |
| Div block | Generic block | Inner Container |
| Heading | `<h1>` to `<h6>` | Heading (Basic) |
| Paragraph | Body text | Text Editor |
| Image | Image with object-fit | Image (Basic) |
| Button | Call to action | Button (Basic) |
| SVG | Inline SVG | none |
| Divider | Line separator | Divider (Basic) |
| YouTube | Embedded video | Video (Basic) |
| Tabs | Tabbed content | none |

The atomic set was labelled Beta during 2026 and keeps growing. Check the Atomic Elements group on the user's install before saying a widget does not exist.

Heading widget note (observed, Elementor Pro 4.x, 2026): it strips `span` classes from its inner HTML. Use `<strong>` or `<b>` for inline emphasis and style it through a class.

## Legacy widgets (avoid in new V4 builds)

Container, Inner Container, Text Editor, Spacer, Google Maps, and the Basic versions of Heading, Image, Video, Button, Divider. They remain for backward compatibility. Legacy widgets were read-only through the Elementor MCP (observed).

**Exception:** Pro feature widgets with no atomic equivalent yet (Nav Menu, Form, and similar) are still the right choice. A native Nav Menu beats a custom-coded mobile menu.

---

## Variables Manager

**Access:** in a field that accepts variables, click ƒ, then + to create; open the full manager from the ƒ menu (gear icon).

Facts (observed, Elementor Pro 4.x, 2026):
- Types: color, font, size, and custom size (custom values such as `clamp()`).
- **One value per variable.** No light/dark values; no per-breakpoint values.
- Font variables hold the family only.
- Values are emitted as `--name` custom properties on the site kit class on `<body>`. A variable named `color_accent` is `var(--color_accent)` in code.
- Editable through the Elementor MCP as well as the panel.

Naming: underscores, by role (`color_text-muted`, `spacing_md`, `size_h1`, `font_body`). Details in references/classes-and-variables.md.

---

## Class Manager

**Access:** Style tab, Classes field, Manage Classes, or from site settings.

- A class holds many properties; each can point at a variable.
- States: Normal / Hover / Focus / Active. Leave unused states empty.
- Breakpoint values: a class can hold different values per breakpoint. Check every breakpoint tab when auditing, including Laptop.
- **Priority order:** classes higher in the list win conflicts with lower ones on the same element (observed, Elementor Pro 4.x, 2026). Reorder in Class Manager or through the MCP.
- Class badge: value from the class. Local badge: instance override, which beats the class without changing it.

Before editing a class, count every element that uses it (references/classes-and-variables.md).
