# Responsive and Device Testing: Elementor V4

Building responsive layouts in V4 and checking them on the devices that matter.

---

## Build rules

- **Breakpoints:** Desktop (base), Tablet (1024px), Phone (767px). Laptop (1366px) is a custom breakpoint you can add in Site Settings > Layout. Overrides cascade down: Tablet applies to Phone unless Phone has its own.
- **Spacing and type scale through tokens.** Variables do not change per breakpoint, so their values use `clamp()` (references/classes-and-variables.md).
- **Breakpoint overrides are for structure:** direction (Row to Column), wrap, order, height auto, hiding. Set them in Elementor's breakpoint settings, not in code. Observed: an old `!important` phone block in a snippet silently overrode every Elementor width.
- **Code only where a script already owns the feature** (a scripted animation, a custom overlay).
- **Port interactions, do not just drop them.** Hover becomes tap or a delayed reveal; a pinned scroll section can stay pinned on phone with fallbacks for reduced motion, short screens, and rotation.

---

## Resizing a browser is not a phone test

Observed repeatedly:
- Automated browser windows enforced a minimum width (around 500px), so phone widths could not be reached.
- The same tools sometimes could not reach laptop width either.
- Desktop resizing does not reproduce touch, the mobile browser toolbars, safe areas, or real scrolling.

Order of trust: **real device > simulator > editor responsive mode > desktop resize.** Use the editor's responsive mode for layout; confirm on a phone.

---

## Simulators are not real devices either

Observed: an iOS status bar bug reproduced on the phone but never in the simulator, which ran an older OS version; research had targeted the wrong version. Four page-side fixes shipped and were removed before the behavior was accepted as browser policy.

For any device-only bug, before writing code, ask for:
1. Device and exact OS version
2. Browser
3. System appearance (light or dark)
4. A screenshot or screen recording

If you cannot reproduce it, say the fix is unconfirmed.

Related iOS Safari finding (observed): invisible full-screen fixed layers (a closed overlay at opacity 0) made Safari tint its toolbars with the overlay's color. Setting `visibility: hidden` on closed overlays fixed it.

---

## Phone checks

- [ ] **Touch targets at least 44px** (2.75rem). Observed: small header links around 13 to 19px tall and 40px social buttons were enlarged.
- [ ] **Safe areas:** fixed or bottom-pinned content padded with `env(safe-area-inset-bottom)` so the browser toolbar does not cover it (observed: a footer element sat under Safari's toolbar until its padding became `calc(<normal padding> + env(safe-area-inset-bottom))`).
- [ ] Every sheet or overlay has a visible close control on phone, and the back gesture closes it where expected.
- [ ] Dark mode checked on the phone too.
- [ ] Rotation and short screens (landscape phone) do not break pinned sections.

---

## Laptop and large-screen pitfalls

- **Check the Laptop breakpoint of every class.** Observed: a dimmed opacity set on a class at the Laptop breakpoint reached real 1280 and 1366px laptop visitors for months.
- **Check 1920 and 2560 widths.** Observed: content grew with width while type capped, so images became oversized. A hard max-width felt too restrictive; a gentle fluid root font-size above laptop width plus a content max-width token worked, because everything was in rem.
- **Scripts with px constants break when the root scales.** Read sizes from the DOM or use rem.

---

## Layout shift and "the page jumps"

- Ask for direction, timing, browser, and scrollbar setting (or a recording) before measuring.
- Test with the site's real rules active. Observed: a fix proven with a site-wide `scrollbar-gutter` rule switched off shifted content in Safari once shipped.
- `overflow: clip` or `hidden` on `<html>` removes the scrollbar and `scrollbar-gutter` stops applying (observed cause of a shift).
- Do not inject CSS after load into pages whose scripts measure at load; load a test copy with the CSS from the start.

---

## Keyboard and accessibility pass

On every breakpoint you ship:
- [ ] Tab through the page: visible focus on every interactive element, logical order
- [ ] Overlays trap and return focus; Escape closes
- [ ] Hover-only reveals have keyboard and touch equivalents
- [ ] Reduced motion setting turns off or simplifies scripted motion
- [ ] Browser zoom to 200% keeps content usable (observed: zoom triggered a scroll library to jump to the top; restore the reader's place)
- [ ] Contrast holds in both themes

---

## Testing behind a preview switch

If the live site must stay safe while a phone version is built, gate the new version per device: a query parameter stores a flag on that device only, a visible badge shows preview mode, and an exit link clears it. Observed side effect: styles that depended on the gate (for example an overflow rule on html/body) broke sticky positioning in preview until scoped.
