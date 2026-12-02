# Color and Contrast: Elementor V4

Choosing a palette, checking contrast, and the traps that break contrast on a V4 site.

---

## Contrast targets (WCAG 2.x AA)

| What | Minimum ratio |
|---|---|
| Body and small text, including small mono, captions, labels | 4.5:1 |
| Large text (about 24px regular, or about 18.7px bold, and up) | 3:1 |
| Meaningful non-text UI: icons, input borders, focus rings | 3:1 |
| Pure decoration (marked `aria-hidden`, no information) | no requirement |

Check ratios with any contrast checker, or compute them in the browser from `getComputedStyle(el).color` and the background behind it.

---

## Choose the palette and check contrast in the same pass

Do not pick colors first and audit later. Each later fix ripples through every pairing.

1. **Define role tokens, not hues.** Surfaces (`--color-bg`, `--color-surface`), text (`--color-text`, `--color-text-muted`, `--color-text-faint`), brand (`--color-accent`, `--color-accent-text`), structure (`--color-border`).
2. **Build a pair table.** Every text token against every surface it can sit on, not just the page background. Observed more than once: a text color passed on the page background but failed on a slightly darker card surface.
3. **Split the brand color.** One value for large display use and non-text accents (`--color-accent`), a darker or lighter text-safe value for small text (`--color-accent-text`).
4. **Give each theme its own accent, tied by hue.** One accent rarely passes on both near-white and near-black.
5. **Record pairs that just pass** (for example "4.5x:1, do not lighten") so nobody nudges them below the line later.
6. **Compare candidates side by side, live, in both themes.** A small test panel that swaps tokens on the real page beats judging swatches. Give dark mode the same number of candidates as light; it is easy to shortcut dark and regret it.

Notes from practice:
- Changing color space (HSL, OKLCH) does not fix contrast. Luminance distance does.
- Any background change is a batch change: recheck every pair that sits on it.
- If the user cannot tell two options apart, drop the toggle between them.

---

## Never fade text with opacity

Observed (Elementor Pro 4.x build, 2026): a contrast audit checked token colors only. Three text elements also had an opacity multiplier set in the panel (Style > Effects > Opacity). Effective contrast was between roughly 1.2:1 and 2:1, a clear fail that the color-only audit missed.

What worked instead:
- Remove the opacity from text.
- Add a dedicated faint color token (`--color-text-faint`) and use it at full opacity. Measure it like any other text color.
- Carry hierarchy with the color tokens (text, muted, faint), not with opacity.

If you must keep opacity somewhere, compute effective contrast of the blended color against its background, in both themes.

**Faint decorative text** (a large ghost number behind a heading, a watermark) may intentionally fall below 3:1. Be honest about it: mark it `aria-hidden="true"`, make sure no information lives only there, and treat it as decoration. Do not claim a low value is "visible enough" because it looked fine on one screen. Observed: faint items were reported as barely visible again and again, on ordinary screens.

Opacity on whole elements for state (disabled, dimmed) is fine. Opacity on decorative lines and borders is not a text contrast issue, but tokenize it if it repeats.

---

## Merge near-identical tokens

If two tokens look the same on screen, one of them is noise.

Observed: two accent tints at very low alpha (a few percent apart) were indistinguishable and one was deleted; a "subtle" border token was not distinct from the normal border; a mid-tone versus text-tone brand toggle showed no visible difference. Each extra near-duplicate is a place for drift and a wrong choice.

Test: put the two tokens side by side on the surfaces they are used on, in both themes. If you cannot point to the difference at normal viewing distance, merge them.

---

## Dark mode pairs are checked separately

Dark mode is a second palette, not an inversion.

- Recompute every pair in dark. Observed: muted text on a dark card surface measured just under 4.5:1, failing small text, while the light pair passed.
- Light-mode shadows (tinted, warm) glow on a dark page. Use a separate shadow color per theme, usually near-black in dark.
- Empty image placeholders and light screenshots become the brightest objects on a dark page. Check every section in dark.
- Some objects may stay light in dark mode on purpose (a printed card, a logo). Decide and record it.
- Thin strokes vanish on translucent or blurred surfaces; bump the weight (for example from 0.75px to about 1.25px).

---

## Elementor-specific traps

- **Hardcoded colors hide in panel fields and shadows.** Search every color field, shadow, and snippet for hex values during any palette change. Observed: a single hardcoded card background survived a full palette scan and was found by the owner in both themes.
- **Panel color variables do not follow a theme switch.** Variables Manager holds one value (observed, Elementor Pro 4.x, 2026). See references/dark-mode-and-fouc.md.
- **Scripts that read colors once go stale.** Observed: callouts colored from values read at page load kept the old theme's colors after a toggle (contrast fell well below 3:1). Another script pointed at a variable that did not exist and always fell back to a light grey. In scripts, set colors as `var(--token)` so the browser resolves them at paint time.
- **Modifiers used at two sizes.** A text-safe accent tuned for body text may be wrong for a display headline. See "Changing a shared class safely" in references/classes-and-variables.md.

---

## Audit checklist

- [ ] Pair table covers every text token on every surface, both themes
- [ ] No opacity on any text (search panel Effects > Opacity and snippets)
- [ ] Faint decorative items are `aria-hidden` and carry no information
- [ ] No hardcoded hex in panel fields, shadows, or snippets
- [ ] Near-identical tokens merged
- [ ] Scripts use `var(--token)`, not colors captured at load
- [ ] Focus rings and meaningful icons at 3:1
