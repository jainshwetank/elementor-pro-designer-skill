# Troubleshooting: Elementor V4

Symptom, cause, fix. Start with the simplest fix (a panel field, a class order, a snippet setting) before changing code.

---

## Layout

**Elements not stacking vertically**
- Direction must be Column. If a class sets it, check the class or override locally.

**Flex child will not fill remaining height**
- Flex child > Flex Size: Custom, grow 1, shrink 0, basis 0%. The parent needs a height (vh, rem, or itself a flex child). Do not use Height 100% on a flex child.

**Two columns stacking on desktop**
- Parent Direction must be Row. Check which breakpoint you are editing; a Tablet or Phone override may be what you are seeing.

**Gap not appearing**
- Gap needs a flex (or grid) parent. Set Display: Flex or use a Flexbox.

**Sticky not sticking**
- Position Sticky on the element itself; no ancestor with Overflow hidden; the parent must be taller than the sticky element.

**Layout broke after moving a container**
- The container was reparented and lost its flex context, inherited values, or selectors tied to its old parent. Undo and fix in place. If a new structure is truly needed, duplicate and move the copy, then recheck every style.

**Centered content sits low in a pinned section**
- A header above the stage pushes the container's center below the viewport's center. Offset with a negative top margin about the header's height and leave a note.

**Absolutely positioned children collapsed**
- Absolute children do not size their parent. Keep one child in flow or give the parent a size or aspect ratio.

**3D rotation looks flat**
- Rotate X and Y need perspective on the parent. For a tilt, use Rotate Z.

**Overlay sits under other content despite a high z-index**
- The Elementor page wrapper creates its own stacking context (observed). Keep the overlay inside the wrapper and position it fixed in place; do not reparent it.

---

## Spacing

**Phone spacing feels wrong after overrides**
- Per-breakpoint px or rem overrides replaced fluid tokens. Remove them, let the `clamp()` tokens work, and change the token or step if it still feels off.

**Unexpected extra space**
- Some widgets ship with default padding. Set it explicitly.

**Uneven gaps between children**
- Child margins compound. Remove them and use Gap on the parent.

---

## Classes and variables

**Two stacked classes, the wrong one wins**
- Conflicts resolve by Class Manager priority, not by the order on the element (observed, Elementor Pro 4.x, 2026). Inspect which rule is crossed out, then reorder in Class Manager, or use a local value for this one element.

**A class edit "does nothing"**
- A stale local value is overriding it (look for the local badge), a higher-priority class sets the same property, or a snippet rule with `!important` wins. Check the computed style.

**Changing a class broke something elsewhere**
- The class was used on elements you did not check. Revert, count usages on every page and template, then change all deliberately or create a new modifier.

**A class lost properties after an MCP update**
- A patch sent longhand properties and the stored shorthand was dropped (observed). Restore from backup and send the full declaration list in replace mode.

**A gradient or easing curve vanished from a class**
- The class parser dropped it (observed once each). Check the generated CSS; use a different technique or a snippet.

**Cards look dim on some laptops**
- A class carries a value at the Laptop breakpoint meant for smaller screens (observed). Check every breakpoint tab of the class.

**Variables Manager shows a different color from the page**
- The Variables Manager twin drifted from the snippet token. Reconcile both in the same step.

---

## Color and contrast

**Faint text is hard to read**
- Opacity on text, or a faint token that fails contrast. Remove opacity; use a measured faint color token at full opacity. Decorative items: `aria-hidden`.

**Contrast passes on the page but fails in a card**
- Text was checked against the page background only. Check every surface it sits on, in both themes.

---

## Dark mode

**An element stays light in dark mode**
- Its panel color field points at a Variables Manager variable (single light value, observed) or holds a hex value. Clear the field and apply a class mapped to a token in the snippet.

**Dark mode not applying at all**
- In the console: does `<html>` have `data-theme="dark"` after the click? If not, the toggle script is not running (published? priority? errors?). If yes, read a token with `getComputedStyle(document.body).getPropertyValue('--color-bg')`.

**Flash of the wrong theme on load**
- The attribute is set too late. Theme init must be a head snippet at priority 1 that only sets `data-theme`.

**Theme flips back or disagrees between pages**
- The init and toggle scripts use different storage keys or different storage types. Use one key in both; remove old keys on load.

**Colors wrong after toggling**
- A script captured colors at load. Use `var(--token)` instead.

**A soft glow around cards in dark mode**
- A light-mode shadow on a dark page. Use a per-theme shadow token.

---

## Interactions

**Animation not triggering**
- Use Scroll into view for below-the-fold reveals; Page load above the fold.

**Element visible before its animation**
- An "Out" type was chosen, or a leftover test interaction left it in its end state.

**Animation feels janky at a steady frame rate**
- Easing or stagger, not performance. Try a gentler curve and fewer delays. Several simultaneous backdrop filters can drop frames.

---

## Custom Code

**Snippet not applying**
- Check status (published, not Draft or Pending), location, priority, and conditions. New snippets default to priority 1, which may print them before a library they need (observed). The Custom Code list paginates; look on every page.

**Snippet depends on another snippet and fails intermittently**
- They share a priority and rely on tie order (unverified behavior). Give the dependency a strictly lower number, or check the dependency exists before running.

**A panel change does nothing**
- A snippet rule with `!important` already sets that property. Search every snippet; edit the original rule or remove the `!important`.

**Inline transition delays ignored**
- A `transition` shorthand with `!important` wiped them. Use the longhand properties.

**Script inline style loses to CSS**
- Use `el.style.setProperty(prop, value, 'important')`.

**Code tested on a draft fails on the home page**
- The page wrapper type differs (observed `wp-page` vs `wp-post`). Target both.

**Lost a snippet edit**
- Snippets keep no revisions (observed). Restore from your backup or from a saved copy of the rendered page source.

**Header changes not showing after an MCP publish**
- The header CSS file did not regenerate (observed once). Save the template in the editor, then purge caches.

---

## SEO and accessibility

**Search or social previews show an old title**
- A second `<title>` or stale OG tags from a head snippet. Let one system own the title; check rendered tags.

**A section reads empty to crawlers**
- Its content is built by a script. Move real content into Elementor widgets, add alt text, a screen-reader description, and a `<noscript>` fallback.

**Skip link goes nowhere**
- The page template dropped the target (observed). Add the target ID and a `main` landmark.

**Inline span styling lost inside a heading**
- The Heading widget strips span classes (observed). Use `<strong>` or `<b>` plus a class mapping.

---

## Editing through an AI tool (MCP)

**Tool says success, page looks unchanged**
- Reads and preview links can be stale (observed). Check the editor, or the public page logged out after publishing. Do not retry the write based on a stale read.

**Preview link does not show the staged change**
- On a published page, staged writes may not be previewable (observed). Back up, publish deliberately, check live.

**MCP returns unauthorized**
- Check where the credentials are configured; observed once, they were exported only in an interactive shell file the tool never loaded. Do not assume the password was revoked.
