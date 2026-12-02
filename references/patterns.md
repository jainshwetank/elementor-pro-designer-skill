# Layout Patterns: Elementor V4

Panel instruction sequences to copy and adapt. Spacing names refer to a token scale (references/classes-and-variables.md); swap in the user's own names.

---

## Full-height section with a bottom-pinned element

Use: hero or opening screen with a scroll cue at the bottom.

```
Flexbox "Section Wrap"
  CLASSES: layout-column
  STYLE > Layout > Align items: center
  STYLE > Size > Min height: 90vh ← LOCAL

  ├── Flexbox "Content"
  │     STYLE > Layout > Justify: center
  │     STYLE > Flex child > Flex Size: custom (grow 1) ← LOCAL
  │     └── [Heading, text, button]
  │
  └── [Scroll cue]
        STYLE > Spacing > Margin bottom: spacing_lg ← LOCAL, variable picker
```

Grow on the content area, not a fixed height; the last child pins to the bottom naturally. At Phone, if content crops, switch height to auto (a structural override).

---

## Two-column layout

```
Flexbox "Row"
  CLASSES: layout-row
  STYLE > Layout > Gap, Column: spacing_lg ← LOCAL, variable picker

  ├── Flexbox "Left Column"
  │     STYLE > Flex child > Flex Size: custom (grow 1, shrink 1, basis 0%) ← LOCAL
  └── Flexbox "Right Column"
        STYLE > Flex child > Flex Size: custom (grow 1, shrink 1, basis 0%) ← LOCAL
```

Unequal columns: basis 60% and 40%. At Phone: Direction to Column. Leave the gap alone; the token scales.

---

## Image in a frame

```
Flexbox "Frame"
  CLASSES: ui-frame                     ← NEW CLASS if reused (it usually is)
    (class sets: Overflow hidden, Radius, Border with color_border)
  STYLE > Size > Width: [rem or %] ← LOCAL
  STYLE > Size > Aspect Ratio: [match the content] ← LOCAL

  └── Image
        CLASSES: ui-frame-image         (Width 100%, Height 100%, Object fit cover)
```

Aspect ratio serves the content: do not force landscape frames on phone screenshots. Before giving a set of images one shared height with `cover`, compare their natural ratios; a very wide image will be cropped badly.

---

## Numbered section header (faint number)

```
Flexbox "Section Header"
  CLASSES: layout-column
  STYLE > Layout > Gap, Row: spacing_xs ← LOCAL

  ├── Paragraph "Number" (e.g. "01")   ← decorative, not a heading
  │     GENERAL > Attributes: aria-hidden = true
  │     CLASSES: text-display mod-faint
  │
  ├── Paragraph "Label" (e.g. "Services")   ← a label, not a heading
  │     CLASSES: text-label
  │
  └── Heading "Title"
        GENERAL > HTML Tag: h2
        CLASSES: text-h2
```

The number gets its faintness from a dedicated faint color token (`mod-faint` mapped to `--color-text-faint`, or a decorative tint token), **not** from Effects > Opacity. Observed: opacity on text gave effective contrast near 1.2:1 and hid the failure from a color-only audit. If the number is meant to be readable, it needs 3:1 as large text. If it is pure decoration, mark it `aria-hidden` and accept that. Confirm the attribute persisted on the live page.

---

## Alternating section backgrounds

```
Section A: no background (inherits the page)
Section B: STYLE > Background > Color: color_surface ← LOCAL, variable picker
           (with a theme switch: leave empty and apply a class mapped to --color-surface)
Section C: no background
```

When a base background changes, recheck every text pair on it in both themes.

---

## Centered section with constrained text width

```
Flexbox "Section"
  CLASSES: layout-column
  STYLE > Layout > Align items: center
  STYLE > Spacing > Padding T/B: spacing_section ← LOCAL

  └── Flexbox "Content"
        CLASSES: layout-column
        STYLE > Size > Max width: size_content-max (about 40rem) ← LOCAL
        STYLE > Layout > Gap, Row: spacing_md
```

Max width on the inner wrapper; the section stays full width.

---

## Divider

```
Div block "Divider"
  CLASSES: ui-divider
    (class sets: Width 100%, Height 1px, Background color_border)
  STYLE > Spacing > Margin T/B: spacing_md ← LOCAL
```

px is fine for a 1px hairline.

---

## Absolute centering inside a container

Do not use `top: 50%; left: 50%; transform: translate(-50%, -50%)`. Percentage translate cannot be set in the panel (observed, Elementor Pro 4.x, 2026) and conflicts with scripts that animate transform.

```
Parent Flexbox
  STYLE > Position > Position: Relative ← LOCAL

  └── Flexbox "Centered Layer"
        STYLE > Position > Position: Absolute ← LOCAL
        STYLE > Position > Inset: 0 / 0 / 0 / 0 ← LOCAL
        STYLE > Layout > Display: Flex, Justify: Center, Align items: Center
        └── [Element to center]
```

If every child of a box is absolute, the box collapses; keep one child in flow or give the box a size or aspect ratio.

---

## Staggered entrance

Per element, Interactions tab:

| Element | Interaction |
|---|---|
| Section header | Scroll into view, Fade In, 300ms, delay 0 |
| Primary content | Scroll into view, Fade In, 400ms, delay 200 |
| Supporting text | Scroll into view, Fade In, 300ms, delay 400 |

Keep total stagger under about 600ms. If elements travel different distances, their arrival already reads as a sequence; extra delay can feel like dead time.

---

## Pinned scroll section (structure only)

The structure is panel-built; the animation needs a Custom Code snippet.

```
Flexbox "Scroll Stage"            ← tall, creates the scroll runway
  STYLE > Size > Height: 300vh to 500vh ← LOCAL
  STYLE > Position > Position: Relative

  └── Flexbox "Sticky Viewport"
        STYLE > Size > Height: 100vh, Width: 100%
        STYLE > Position > Position: Sticky, Anchor offset: 0

        ├── Section Header
        └── Flexbox "Stage Area"
              STYLE > Position > Position: Relative
              STYLE > Flex child > Flex Size: custom (grow 1)
              ├── Layer A   (absolute, inset 0)
              └── Layer B
```

Lessons (observed, Elementor Pro 4.x builds, 2026):
- 200vh is rarely enough runway for a multi-step sequence.
- No ancestor of the sticky element may have Overflow hidden.
- **Centered in the container is not centered in the viewport.** A header above the stage pushes the center down. Compensate deliberately (a negative top margin on the centered content about the header's height) and note why, so nobody removes it.
- Tie the sequence to scroll progress and make it reversible; timers and one-shot flags get stuck when users scroll back or scroll fast.
- On phone, keep the mechanic where it works, with fallbacks for reduced motion, short screens, and rotation.

---

## Theme-aware component

```
Flexbox "Card"
  CLASSES: ui-card mod-panel
  STYLE > Background > Color: (empty)        ← theme color comes from the token mapping
  STYLE > Border > Color: (empty)
```

In the token snippet: `.mod-panel { background-color: var(--color-surface); }`. A panel color variable here would stay light in dark mode (references/dark-mode-and-fouc.md).
