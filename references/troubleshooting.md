# Troubleshooting — Elementor V4

Symptoms, causes, and fixes for common V4 visual builder problems.

---

## Layout problems

**Elements not stacking vertically inside a Flexbox**
- Check Direction. It must be set to ↓ (down/column), not → (right/row).
- If a class is setting the direction, you need to override it locally or check the class.

**Flex child won't fill remaining height**
- Set Flex child > Flex Size: Custom → Grow: 1, Shrink: 0, Basis: 0%.
- The parent must have a defined height (vh, px, or flex itself) for grow to work.
- Never use `height: 100%` on a flex child — use grow instead.

**Two columns stacking vertically on desktop**
- Parent Flexbox Direction must be → right (row), not ↓ down (column).
- If a class forces column direction, override locally at desktop breakpoint.

**Gap not appearing between elements**
- Gap only works on Flexbox parents. If the parent is a Div block (non-flex), gap has no effect.
- Solution: Change parent to Flexbox, or use Spacing > Margin on individual children.

**Element overflowing its parent**
- Set parent: Size > Overflow: hidden.
- Check if a fixed width or min-width on the child exceeds the parent.

**Sticky element not sticking**
- Position must be set to Sticky on the element itself.
- The parent must not have `overflow: hidden` — this breaks sticky.
- Anchor offset controls how far from the top the element sticks.

---

## Spacing problems

**Padding not applying symmetrically**
- Check if the link toggle (chain icon) is active. If not, T/R/B/L are set independently.
- Check if a class is setting conflicting padding — the "local" badge will show if it's an override.

**Margin between elements is uneven**
- If you're using margin on children, gaps will compound between some elements.
- Solution: Remove child margins, use Gap on the parent Flexbox instead.
- Use child margin only for one-off irregular spacing needs.

---

## Typography problems

**Font size not changing**
- A class might be setting the font size and you're editing a local override that's not taking effect.
- Check if the Typography > Font size field shows a class badge or "local" badge.
- If class badge: change the class in Class Manager, or override locally.

**Text color not matching variable**
- Make sure the color field shows the variable name, not a hex value.
- If it shows hex: click the color picker, select the variable icon (ƒ), choose the variable.

**Line height making text feel too tight or loose**
- Line height is hidden under Style > Typography > Show more.
- For body text, 1.5–1.6 is standard. For headings, 1.1–1.2 is standard.

---

## Dark mode problems

**Dark mode not applying**
- Check that the Design Tokens snippet contains `[data-theme="dark"]` variable overrides.
- Check that the toggle button has the `data-theme-toggle` attribute set in General tab → Attributes.
- Check that the Dark Mode Toggle snippet is active and in the footer position.
- Open browser DevTools and verify `html` element has `data-theme="dark"` attribute after clicking toggle.

**Some elements not switching in dark mode**
- Only elements using CSS variables will switch. Hardcoded hex colors will not.
- Find the element, check each color field — replace any hex values with the appropriate variable.

**Flash of wrong theme on page load**
- The Dark Mode Toggle snippet reads localStorage on load, but the FOUC snippet may be delaying visibility.
- Ensure the `data-theme` attribute is applied before `visibility: visible` is triggered.
- Solution: Move the localStorage read to an inline `<script>` in `<head>` (before the FOUC snippet fires).

---

## Interaction problems

**Animation not triggering**
- Trigger must be "Scroll into view" for scroll-based reveals.
- Test by scrolling the element out of view and then back in.
- If the page loaded with the element already visible, "Scroll into view" never fires — use "Page load" instead for above-the-fold elements.

**Animation playing too early / element visible before animation**
- The "Out" direction (Fade Out, Slide Out) is for exit animations. You likely want "In".
- If elements are visible before scroll, check if a previous animation left them in a visible state.

**Multiple animations on one element conflicting**
- Check the Interactions tab — it stacks. If there's a leftover animation from testing, delete it (✕ button).
- Two "Fade In" animations on the same element will both fire and may conflict.

**Interaction not showing in Interactions tab**
- The Interactions tab is Tab 3 (not Style, not General). Make sure you're on the right tab.
- Only available on elements in Elementor V4 — not on legacy V3 widgets.

---

## Custom Code problems

**Custom Code snippet not applying**
- Check the snippet is set to Active (toggle in the snippet list).
- Check the Location: `<head>` for CSS, footer for JS.
- Check for syntax errors — even a missing `;` will break the entire snippet.

**CSS variable not resolving**
- Variable names in Custom Code use `--` prefix: `var(--color_accent)`.
- Check that the variable is defined in `:root` in the Design Tokens snippet.
- Elementor adds `--` automatically to variables defined in Variables Manager, but Custom Code snippets must use the full `var(--name)` syntax.

**Design Tokens snippet growing too large**
- Only color variables and class-to-color mappings belong here.
- If you're adding layout rules, animations, or component styles — move them to a new, named snippet.
