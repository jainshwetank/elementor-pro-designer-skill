# Dark Mode and FOUC: Elementor V4

A light/dark theme switch on a V4 site, without a flash of the wrong theme. Only build this if the site has a theme switch.

---

## Why custom code is unavoidable

- **Variables Manager cannot do dark mode.** Each variable holds one value, with no mode field (observed, Elementor Pro 4.x, 2026). Elementor V4 has no built-in theme switch.
- **The theme must be known before first paint.** Only a synchronous script in `<head>` can set it in time. An HTML widget or a body-end snippet runs after the page has painted, so visitors see a flash of the default theme first (FOUC).

So theming is plain CSS custom properties keyed on an attribute on `<html>`, set by a tiny head script.

---

## Architecture

| Order | Where | Job |
|---|---|---|
| 1 | Custom Code, Location **head**, Priority **1**, Entire site | **Theme init.** Reads a stored override; if none, uses the system setting. Sets `data-theme` on `<html>`. Nothing else. |
| 2 | Custom Code, head, a later priority | **Tokens.** One `<style>`: light values on `:root`, dark values on `[data-theme="dark"]`, then class-to-token color mappings. Color and theme only. |
| 3 | Header template: an HTML widget with the button and its script (or a body-end snippet) | **Toggle.** Flips the attribute, stores an override only when it differs from the system, updates the button label, follows system changes when no override exists. |
| 4 | Any feature script | Uses `var(--token)` for colors, never colors captured at load. Swaps theme-specific media by watching `data-theme`. |
| 5 | Elementor panel | Theme-aware elements get a class mapped in the tokens snippet; their panel color fields stay **empty**. |

Priority only orders snippets within one location, and head always prints before body (references/custom-code.md).

---

## 1. Theme init (head, priority 1)

```html
<script>
(function () {
  if (window.__themeInit) return;
  window.__themeInit = true;
  var KEY = 'theme-override';          // must match the toggle script
  var theme = null;
  try { theme = sessionStorage.getItem(KEY); } catch (e) {}
  if (theme !== 'light' && theme !== 'dark') {
    theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  }
  document.documentElement.setAttribute('data-theme', theme);
})();
</script>
```

- Keep it tiny and dependency-free.
- Wrap storage in `try/catch`: storage access can throw in some private modes and embedded contexts.
- Do not put anything else in this snippet.

---

## 2. Tokens (head, later priority)

Use your own token names. Keep them **different from Elementor's Variables Manager names** (for example `--color-text` in the snippet, `color_text` in Variables Manager) so it is obvious which layer an element uses.

```html
<style>
:root {
  color-scheme: light;
  --color-bg: #ffffff;
  --color-surface: #f4f4f4;
  --color-text: #1a1a1a;
  --color-text-muted: #4d4d4d;
  --color-text-faint: #6b6b6b;
  --color-accent: #2f6fde;
  --color-accent-text: #2558b3;
  --color-border: #d9d9d9;
  --shadow-card: 0 0.5rem 1.5rem rgba(0, 0, 0, 0.08);
}
[data-theme="dark"] {
  color-scheme: dark;
  --color-bg: #121212;
  --color-surface: #1c1c1c;
  --color-text: #f0f0f0;
  --color-text-muted: #c4c4c4;
  --color-text-faint: #9a9a9a;
  --color-accent: #7aa7ff;
  --color-accent-text: #7aa7ff;
  --color-border: #333333;
  --shadow-card: 0 0.5rem 1.5rem rgba(0, 0, 0, 0.5);
}

/* Class-to-token mappings: the Elementor class sets type, this sets color */
.mod-subtle  { color: var(--color-text-muted); }
.mod-faint  { color: var(--color-text-faint); }
.mod-highlight { color: var(--color-accent-text); }
</style>
```

The hex values are placeholders. Measure every pair (references/color-and-contrast.md).

**About `!important` in mappings.** If the Elementor class or element sets no color, a plain rule like the ones above can work (unverified as a general rule). In the observed build, mappings needed `!important` to win over Elementor's own rules. That works, but every later panel color edit on those elements silently does nothing. Try without it first, check the computed color, and add it only where needed (references/custom-code.md, "!important and its cost").

Keep this snippet to color and theme. No layout, spacing, or animation.

An optional theme transition (`transition: background-color, color, border-color` on a short duration) is fine; exclude `img, video, canvas, svg, iframe`.

---

## 3. Toggle (header HTML widget or body-end snippet)

```html
<button type="button" class="theme-toggle" aria-label="Switch to dark theme">
  <!-- icon -->
</button>
<script>
(function () {
  if (window.__themeToggle) return;
  window.__themeToggle = true;
  var KEY = 'theme-override';          // same key as the init script
  var root = document.documentElement;
  var mq = window.matchMedia('(prefers-color-scheme: dark)');

  function system() { return mq.matches ? 'dark' : 'light'; }
  function stored() {
    try { return sessionStorage.getItem(KEY); } catch (e) { return null; }
  }
  function remember(theme) {
    try {
      if (theme === system()) sessionStorage.removeItem(KEY);   // matches system: no override
      else sessionStorage.setItem(KEY, theme);
    } catch (e) {}
  }
  function apply(theme) {
    root.setAttribute('data-theme', theme);
    var label = theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme';
    document.querySelectorAll('.theme-toggle').forEach(function (b) {
      b.setAttribute('aria-label', label);
    });
  }

  apply(root.getAttribute('data-theme') || stored() || system());

  document.addEventListener('click', function (e) {
    if (!e.target.closest('.theme-toggle')) return;
    var next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
    remember(next);
    apply(next);
  });

  function onSystemChange() { if (!stored()) apply(system()); }
  if (mq.addEventListener) mq.addEventListener('change', onSystemChange);
  else if (mq.addListener) mq.addListener(onSystemChange);
})();
</script>
```

**Storage choice.**
- `sessionStorage`: every new visit follows the system theme; a click overrides only for that browser session. This is what the observed build settled on after the owner asked for "system first".
- `localStorage`: one click sticks forever, even after the system theme changes.

Both are valid. Choose deliberately, and use **one key name in both scripts**. Observed: two scripts wrote the theme under two different keys, storage held "dark" under one and "light" under the other, and the page disagreed with itself. If you change keys or storage, have the toggle remove the old keys on load.

**Why the button lives in your own markup.** Custom attributes set through General > Attributes did not always persist on some widgets (observed on Heading widgets, Elementor Pro 4.x, 2026). A button inside an HTML widget, or a class you control, is a reliable hook.

---

## The panel side: leave theme colors empty

Panel color fields pointed at Variables Manager colors **stay on the light value in dark mode** (observed, Elementor Pro 4.x, 2026). Example: a card background set to a Variables Manager surface color stayed light on a dark page.

Why: Elementor emits Variables Manager values on the site kit class on `<body>` (observed in generated kit CSS, 2026). Your snippet's tokens use other names, so a panel field pointing at an Elementor variable never sees them. Redefining Elementor's own variable names on `:root` or `html` does not help either, because the declaration on `<body>` is closer to every element and wins. Overriding them on a body-level selector per theme might work but is fragile and unverified.

What to do for each theme-aware element:
1. Leave the panel color field (text, background, border) empty.
2. Apply a class whose color comes from a token mapping in the snippet.
3. Keep Variables Manager colors as light-value twins for non-theme use only, and reconcile them during color changes (references/classes-and-variables.md, "drift").

If a panel color variable is already set on many elements, either clear them or add explicit dark overrides for those classes in the snippet. Audit with the check below.

---

## Verify with getComputedStyle

Run in the browser console on the live page, once per theme:

```js
// Which theme is active
document.documentElement.getAttribute('data-theme');

// Token values resolved on the page
getComputedStyle(document.body).getPropertyValue('--color-bg');

// What an element actually renders
getComputedStyle(document.querySelector('.your-card')).backgroundColor;

// Elements whose color did not change between themes (run in each theme and compare)
[...document.querySelectorAll('h1, h2, h3, p, a, button, .e-con')]
  .map(el => [el.className, getComputedStyle(el).color, getComputedStyle(el).backgroundColor]);
```

If an element shows the same color in both themes, look for a panel color variable, a hex value, or a more specific rule.

---

## FOUC checklist

- [ ] Init snippet is head, priority 1, Entire site, published
- [ ] Init sets `data-theme` and nothing else; storage wrapped in try/catch
- [ ] Same storage key in init and toggle
- [ ] Any loading-state CSS that must apply from first paint is also in head, not body end (observed: a body-end placeholder snippet arrived far too late on a slow connection)
- [ ] A hard reload in each system theme, logged out and with throttling, shows no flash

---

## Dark mode pitfalls

- **Test dark with the same rigor as light.** Do not assume light decisions translate.
- **Light shadows glow on dark pages.** Use a per-theme shadow token.
- **Scripts that cache colors go stale after a toggle.** Use `var(--token)`.
- **Theme-specific media** (light and dark video posters, screenshots) needs its own swap: pick the source by `data-theme` and watch the attribute with a `MutationObserver`.
- **Full-page textures on pseudo-elements fight Elementor stacking contexts.** Observed: a fixed `body::before` texture let footer content paint above the hero. Put page-wide textures on the page wrapper's background instead. The wrapper's `data-elementor-type` can differ between pages and posts (observed `wp-page` on drafts, `wp-post` on a post-type home page), so target both.
- **iOS Safari's status bar area** may not take a light page color when the phone is in dark appearance. Several page-side fixes failed in one build; it was accepted as browser behavior (observed on a recent iOS version, 2026). Ask for OS version, appearance setting, and a screenshot before trying (references/responsive-testing.md).
