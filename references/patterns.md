# Layout Patterns — Elementor V4

Production-tested panel instruction sequences. Copy and adapt.

---

## Pattern: Full-height section with bottom-pinned element

Use case: Hero sections, opening screens with a scroll cue pinned to the bottom.

```
Flexbox "Section Wrap"
  CLASSES: [your section class]
  STYLE > Layout > Direction: Column
  STYLE > Layout > Align items: center
  STYLE > Size > Height: 100vh or 90vh ← LOCAL

  ├── Flexbox "Content"
  │     STYLE > Layout > Justify: center
  │     STYLE > Layout > Align: center
  │     STYLE > Flex child > Flex Size: custom (grow 1) ← LOCAL
  │     └── [Headings, CTAs, etc.]
  │
  └── [Scroll cue or bottom element]
        STYLE > Spacing > Margin bottom: [spacing variable] ← LOCAL
```

Key: Use `Flex child > Flex Size: grow 1` on the content area, not a fixed height.
The bottom element pins naturally because it's the last flex child.

---

## Pattern: Two-column layout

Use case: Image + text, metric + description, any side-by-side arrangement.

```
Flexbox "Row"
  STYLE > Layout > Direction: Row
  STYLE > Layout > Align items: center
  STYLE > Layout > Gap, Column: [spacing variable] ← LOCAL

  ├── Flexbox "Left Column"
  │     STYLE > Flex child > Flex Size: custom (grow 1, shrink 1, basis 0%) ← LOCAL
  │     └── [Content]
  │
  └── Flexbox "Right Column"
        STYLE > Flex child > Flex Size: custom (grow 1, shrink 1, basis 0%) ← LOCAL
        └── [Content]
```

For unequal columns (e.g., 60/40): set basis to `60%` and `40%` respectively.
At Phone breakpoint: change Direction to Column for stacking.

---

## Pattern: Image in a frame

Use case: Screenshots, mockups, any image that needs contained sizing.

```
Flexbox "Frame"
  STYLE > Size > Width: [specific px or %] ← LOCAL
  STYLE > Size > Aspect Ratio: [match content — 16/10, 4/3, etc.] ← LOCAL
  STYLE > Border > Radius: 4px ← LOCAL
  STYLE > Size > Overflow: hidden ← LOCAL

  └── Image
        STYLE > Size > Width: 100% ← LOCAL
        STYLE > Size > Height: 100% ← LOCAL
        STYLE > Size > Object fit: cover ← LOCAL
```

Important: Aspect ratio should serve the content. Don't force landscape framing on portrait content (e.g., phone screenshots, tall app UIs). Let the content dictate the frame shape.

---

## Pattern: Step/section header

Use case: Numbered section headers that communicate hierarchy.

```
Flexbox "Step Header"
  STYLE > Layout > Direction: Column
  STYLE > Layout > Gap, Row: [small spacing variable] ← LOCAL

  ├── Heading "Number" (e.g., "01")
  │     CLASSES: [your display/muted class]
  │     STYLE > Typography > Size: 72px ← LOCAL
  │     STYLE > Typography > Weight: 200 ← LOCAL
  │     STYLE > Effects > Opacity: 6% ← LOCAL
  │
  ├── Heading "Label" (e.g., "Step 1")
  │     CLASSES: [your overline/label class]
  │
  └── Heading "Title" (e.g., "The pattern")
        CLASSES: [your h2 class]
```

The ghost number (6% opacity) creates depth without competing with the headline.

---

## Pattern: Alternating section backgrounds

Use case: Visual rhythm between content sections.

```
Section A: no background (inherits body background)
Section B: STYLE > Background > Color: [secondary bg variable] ← LOCAL
Section C: no background (inherits body background)
```

Never alternate with hardcoded colors — always use variables so dark mode works.

---

## Pattern: Centered section with constrained text width

Use case: Long-form text sections where line length needs limiting for readability.

```
Flexbox "Section"
  STYLE > Layout > Direction: Column
  STYLE > Layout > Align items: center
  STYLE > Spacing > Padding [T/B]: [large spacing variable]

  └── Flexbox "Content"
        STYLE > Size > Max width: 640px ← LOCAL
        STYLE > Layout > Direction: Column
        STYLE > Layout > Gap, Row: [medium spacing variable]
        └── [Paragraphs, headings]
```

Apply max-width on the inner content wrapper, not the section itself. The section stays full-width.

---

## Pattern: Horizontal rule / section divider

Use case: Visual separation within a section (not between sections).

```
Div block "Divider"
  STYLE > Size > Width: 100%, Height: 1px ← LOCAL
  STYLE > Background > Color: [use border/muted variable] ← LOCAL
  STYLE > Spacing > Margin [T/B]: [spacing variable] ← LOCAL
```

Use a Div block, not the Divider widget — more control, consistent class system.
