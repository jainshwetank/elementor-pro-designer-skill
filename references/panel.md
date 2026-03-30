# Panel Reference — Elementor V4

## Widget Panel: 3 Tabs

Every widget in V4 has exactly three tabs: **General**, **Style**, **Interactions**.

---

### Tab 1: General

- **HTML Tag** — Div / Section / Header / Footer / Main / Article / Nav / Aside
- **Link** — (+) button to add
- **ID** — text field (use for anchor links or JS hooks; leave blank otherwise)
- **Attributes** — (+) button to add custom `data-*` attributes (e.g., `data-theme-toggle`)
- **Display Conditions** — Elementor Pro only; show/hide by user role, URL, date, etc.

---

### Tab 2: Style

Properties listed top to bottom as they appear in the panel.

**Classes**
At the top of the Style tab. Type a class name to apply from Class Manager. Multiple classes stack — separate with spaces. "local" badge = instance override. Class badge = global class property.

**Layout**
- Display: `Block` / `Flex` (default) / `In-blk` / `None` / `Inline-flex`
- Direction (Flex only): `Row` (default) / `Column` / `Row reversed` / `Column reversed`
- Justify content: flex-start / center / flex-end / space-between / space-around / space-evenly
- Align items: flex-start / center / flex-end / stretch
- Gap: Column gap (px) + Row gap (px), link toggle to sync
- Wrap: nowrap / wrap / wrap-reverse

Flex child sub-section (visible when element is inside a Flex parent):
- Align self: auto / flex-start / center / flex-end / stretch
- Order: integer
- Flex Size: Fill space (grow 1) / Fit content / Fixed / Custom (grow + shrink + basis)

**Spacing**
- Margin: T / R / B / L, link toggle, units: px / % / vw / vh / em / rem
- Padding: T / R / B / L, link toggle, same units
- Note: some V4 widgets have a **default padding of 10px**. Always check and set to 0 if not needed.

**Size**
- Width, Height, Min width, Min height, Max width, Max height
- Units: px / % / vw / vh / em / rem
- Overflow: visible / hidden / auto / scroll
- (Show more): Aspect Ratio, Object fit (cover / contain / fill / none)

**Position**
- Position: default / relative / absolute / fixed / sticky
- Inset (top / right / bottom / left) appears when non-default
- Z-index
- Anchor offset (for sticky)

**Typography**
- Font family — picker; use variable picker (ƒ) to reference a font variable
- Font weight: 100 / 200 / 300 / 400 / 500 / 600 / 700 / 800 / 900
- Font size + unit — use variable picker (ƒ) for a size variable or clamp value
- Text align: left / center / right / justify
- Text color — picker; use variable picker (ƒ) to reference a color variable
- (Show more): Line height, Letter spacing, Word spacing, Text decoration, Text transform, Direction (LTR/RTL), Font style (italic), Text stroke

**Background**
- Color — picker; use variable picker (ƒ) to reference a background variable
- Overlay (+): add gradient or image overlays
- Clipping: text / content-box / border-box / padding-box

**Border**
- Width: T / R / B / L or all, link toggle
- Color — picker; use variable picker (ƒ)
- Type: none / solid / dashed / dotted / double / groove / ridge
- Radius: TL / TR / BR / BL, link toggle

**Effects**
- Blend mode
- Opacity: 0–100%
- Box shadow (+): color, X, Y, blur, spread, inset toggle
- Transform (+): rotate, scale, translate, skew
- Transitions (+): property, duration, timing, delay
- Filters (+): blur, brightness, contrast, grayscale, hue-rotate, invert, saturate, sepia
- Backdrop filters (+): same options, apply to background behind element

**Custom CSS**
Code editor at the very bottom of the Style tab. **Always leave this empty.** Use classes and panel settings instead.

---

### Tab 3: Interactions

Add (+) button at the top. Multiple interactions can be stacked on one element.

- **Trigger**: Page load / Scroll into view
- **Effect**: Fade / Slide / Scale
- **Type**: In / Out
- **Direction**: Up / Down / Left / Right
- **Duration**: 0 / 100 / 200 / 300 / 400 / 500 / 750 / 1000 / 1250 / 1500 ms
- **Delay**: 0 / 100 / 200 / 300 / 400 / 500 / 750 / 1000 / 1250 / 1500 ms
- **Preview**: ▶ play button
- **Delete**: ✕

---

## Atomic Widgets (V4 — use these)

| Widget | Purpose | Replaces (V3) |
|---|---|---|
| Flexbox | Layout container with flex | Container |
| Div block | Generic non-flex block | Inner Container |
| Heading | `<h1>`–`<h6>` text | Heading (Basic) |
| Paragraph | Body / rich text | Text Editor (Basic) |
| Image | Image with object-fit | Image (Basic) |
| Button | CTA button | Button (Basic) |
| SVG | Inline SVG | — |
| Divider | `<hr>` line separator | Divider (Basic) |
| YouTube | Embedded video | Video (Basic) |
| Tabs | Tabbed content | — |

## Legacy Widgets (V3 — avoid in new V4 builds)

Container, Inner Container, Text Editor, Spacer, Google Maps.

These still exist for backward compatibility. Do not use in new V4 builds.

---

## Variables Manager

**How to access:**
- When editing a color/size field in the Style tab: click the ƒ variable icon in the field, then the **+** button to create a new variable
- Direct access: ƒ icon → **gear icon** (⚙) to open the full Variables Manager

Variables are CSS custom properties. Elementor stores them with a `--` prefix, so a variable named `color_accent` is referenced in code as `var(--color_accent)`.

**Naming convention:** Use underscores as separators.
```
color_accent        → brand accent color
color_primary       → primary text or brand color
color_bg-primary    → background colors, text colors, border colors
spacing_md          → padding, margin, gap values
font_heading        → font family
size_section-pad    → composite spacing for sections
```

**Using clamp() for responsive variables:**
Define fluid values in Variables Manager so they scale without per-breakpoint overrides.
```css
/* Font size that scales from 2rem at mobile to 4rem at desktop */
clamp(2rem, 5vw, 4rem)

/* Spacing that scales from 1rem to 2rem */
clamp(1rem, 3vw, 2rem)
```
Enter the clamp expression directly as the variable value. Apply to font sizes, section padding, and gap values to handle most responsiveness in one place.

---

## Class Manager

**How to access:** Style tab → Classes field → type a class name → "Manage Classes" link, or via Elementor site settings.

**What a class stores:**
A class can hold multiple properties, and each property can reference a variable. Example: a `t-body` class might set font-family (via `var(--font_body)`), font-size (via `var(--size_body)`), line-height (1.55), and color (via `var(--color_text-primary)`) — all in one class.

**Four states per class:**
Every class in V4 has four state tabs:
1. **Normal** — default appearance
2. **Hover** — on mouse over
3. **Focus** — keyboard focus
4. **Active** — active/pressed state

Set each state as needed. Hover is the most commonly used beyond Normal. Leave states empty if no change is needed for that state.

**Class badge vs local badge:**
When a class property is applied and not overridden: shows the class badge (class name).
When you override a class property for one specific element: shows "local" badge. This does not modify the class itself — it's an instance override.
