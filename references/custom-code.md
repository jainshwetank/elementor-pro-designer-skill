# Custom Code: Elementor V4

Custom Code (Elementor > Custom Code, Pro) injects HTML, CSS, and JavaScript into pages. It is the last step in the decision guide: use it for theme switching, scripts, libraries, and head tags. Styling that the panel can do belongs in classes and variables.

---

## Locations and priority

| Setting | What it does |
|---|---|
| **Location** | `head`, `body start`, or `body end`. Head always prints before body, whatever the priority. |
| **Priority** | A dropdown from **1 to 10** (observed, Elementor Pro 4.x, 2026). Lower prints first. It orders snippets **only within the same location**. |
| **Default priority** | New snippets default to **1** (observed). A new body-end snippet can therefore print before a library loader you set at a higher number. |
| **Ties** | Snippets sharing a priority appeared to follow creation order (observed twice, mechanism unverified, not documented). Never depend on it. |
| **Conditions** | Where it prints (Entire site, specific pages). Observed once: the conditions dialog reloaded the page and the first publish of a new snippet did not save. Check the list after publishing. |
| **Status** | Draft or Pending snippets output nothing. The Custom Code list paginates (observed: 20 per page), so a forgotten snippet can hide on page 2. |

**Dependencies need a strictly lower number** in the same location (or an earlier location). Better still, have the dependent script check its dependency exists before running.

Planning tip: with only 10 slots per location, leave gaps. For example: theme init 1, tokens 3, library loader 3 in body end, feature scripts 5 to 8, late fixes 10.

**When a snippet "does nothing", check settings first:** location, priority, status, conditions. Observed: a new snippet at default priority 1 printed before the animation library it used. The fix was one dropdown; a defensive code rewrite was unnecessary.

---

## Organization

- **One job per snippet.** Each library, feature, or section gets its own named snippet ("Theme Init", "Theme Tokens", "Animation Library Loader", "Pricing Scroll Sequence"). Never "Custom code 3".
- **Shared libraries load once,** in their own loader snippet at a lower priority than everything that uses them. Do not make consumers poll with timeouts until a library appears.
- **Section code lives in that section's snippet,** not in a new site-wide snippet.
- **The tokens snippet holds color and theme only.**
- **Panel-capable styling goes in Elementor classes,** not in a snippet.
- **Keep an inventory** (name, location, priority, status, job) outside Elementor. Observed: the theme init snippet itself was missing from an inventory because it sat on page 2 of the list.

---

## Writing snippets that survive

**IIFE plus run-once guard as the first statement:**

```js
(function () {
  'use strict';
  if (window.__pricingScroll) return;
  window.__pricingScroll = true;
  // ...
})();
```

- `'use strict'` only works as the very first statement in the function. Put the guard right after it.
- Blocks appended later inside the same snippet get their own guard.
- Why guard: duplicate execution was reported after template imports, though no incident was recorded (unverified). The guard costs one line.
- After edits, a console check that every expected guard is `true` confirms each snippet ran once. Keep that list current when snippets are added or retired.

**Partial edits delete neighbors.** Observed twice: a replacement anchored on "the last `})();` in the snippet" removed a separate block appended after it; a three-function replacement deleted a fourth. Anchor on the block's own start and end markers, check the removed length, and when handing over, give the full snippet body or name exactly what to keep.

**Declare before you call.** An init function that runs at the top and uses a variable declared further down crashes on load; a syntax check will not catch it. Run the snippet once on a sandbox page and watch the console.

**Editor quirks** (observed once, Elementor Pro 4.x, 2026):
- `/* */` comments wrapped around HTML caused a save error. Use `<!-- -->` in HTML, `/* */` only inside `<style>` or `<script>`.
- The code editor flagged every `--custom-property` line with a warning ("Expected RBRACE"). The snippet saved and worked; the warning appeared harmless (unverified).

---

## No revision history: back up before every edit

Custom Code snippets keep no WordPress revisions (observed, Elementor Pro 4.x, 2026). Page and element edits do; snippets do not.

- Before every edit, copy the current body to a dated backup file.
- Before a big batch, also save the rendered page source, which contains every snippet body as printed.
- If a tool refuses to show snippet code (some browser automation tools block code containing storage calls or query strings, observed), copy it from the rendered page source instead.

---

## `!important` and its cost

V4 element styles use generated, specific selectors. Plain snippet CSS often loses, so snippet rules drift toward `!important`. It wins over classes and local styles, and then it fights every later edit. Costs observed in one build:

- A panel change "did nothing" because a snippet rule with `!important` already set that property.
- A radius set on the element was overridden by a more specific snippet rule.
- Inline transition timing was ignored because a class rule used `transition` shorthand with `!important`, which also wipes per-element delays. Use the longhands (`transition-property`, `transition-duration`, `transition-timing-function`).
- A script's inline style lost to CSS `!important` until it used `el.style.setProperty(prop, value, 'important')`.
- Phone widths set in Elementor were overridden by an old `!important` block in another snippet and had to be fixed at the source.

Rules:
- Prefer changing the panel value or the class.
- If a snippet must win, edit the original rule rather than adding a second one elsewhere.
- **Before blaming cache or the panel,** read the computed style in the inspector and search every snippet for a more specific or `!important` rule.

Other Elementor CSS facts:
- Generated class names (`e-con`, `e-flexbox-base`, `e-1a2b3c`) carry no meaning and change when elements are recreated. Target an ID or a class you added.
- The page wrapper (`[data-elementor-type]`) creates a stacking context (observed `z-index: 2`). Fixed overlays inside it must account for that. Its type value differed between pages and a post-type home page (observed `wp-page` and `wp-post`), so selectors aimed at it should cover both.

---

## What Custom Code cannot do

Custom Code only injects into the page. For anything the server must answer, use a PHP snippets plugin (or a child theme):

- HTTP security headers, redirects, hiding REST routes
- Text routes such as `/llms.txt`
- Changing attributes WordPress prints on images (`loading`, `sizes`)
- Removing assets before they are printed

WordPress filter priorities (for example 20) are unrelated to Elementor snippet priority.

JSON-LD structured data is just a `<script type="application/ld+json">` tag, so it can live in a head Custom Code snippet.

---

## After every publish

- Purge any page or host cache, then check on a logged-out private window.
- After editing a header or footer template through the MCP, confirm its CSS file regenerated. Observed once: it did not until the template was saved in the editor.
- Run the console guard check.

---

## Testing before handing over

- Run it once on a sandbox page; watch the console.
- Test against the site as installed. If you switch off a site-wide rule to make a test pass, find who sets it first. Observed: a fix proven with a site-wide scrollbar rule turned off shipped and double-compensated in Safari.
- Do not inject test CSS after load into a page whose scripts measure at load; results lie. Load a copy with the CSS in place from the start.
- Live console experiments: two or three, then write the deployable snippet. Make injected prototypes idempotent so a second run does not double the effect.
