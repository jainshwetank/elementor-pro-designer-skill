# Performance: Elementor V4

What actually moved loading speed on a V4 site, in the order to try it.

---

## Ground rules

- **Image quality beats the PageSpeed score.** On a design-led site, never downscale or lossy-recompress images for a score without asking. Observed: a media pass resized images to about 2.4 times display size and re-encoded animated GIFs lossy; the score did not move and the owner had every image reverted because they looked blurry. Lossless optimization, correct `sizes`, and lazy loading stayed.
- **Test logged out.** Logged-in pages carry admin bundles visitors never get (observed: an analytics plugin's admin assets multiplied page weight). Use a private window.
- **PageSpeed varies run to run.** Mobile scores swung several points with the same configuration (observed). Take the median of three runs per state before attributing a change, and judge by real slow-line timing too.

---

## 1. V4 images lack a `sizes` attribute

Observed (Elementor Pro 4.x, 2026): V4 image widgets print `srcset` without `sizes`. Without `sizes`, browsers assume the image fills the viewport and download the largest file.

Fix: add `sizes` to images. One working approach was a small head script that sets `sizes="auto, 50vw"` on lazy images as they parse (`auto` lets supporting browsers use the real layout width; the fallback covers the rest). On one page, image bytes for the tagged images dropped to under a fifth, with no visible change (observed, measured on a wide desktop screen).

Notes:
- `sizes="auto"` only applies to lazy images; eager images need a real width hint.
- Server-side, the same can be done by filtering the image tag WordPress prints (PHP snippets plugin).
- Fix `sizes` before considering any resizing.

---

## 2. Elementor forces the first images to load eagerly

Observed (Elementor Pro 4.x, 2026): Elementor's image loading marks the first three images eager, and the WordPress threshold filter (`wp_omit_loading_attr_threshold`) did not change it. A PHP filter on `wp_content_img_tag` (priority 20) made them lazy.

- Only do this if those images are below the fold.
- Check that `fetchpriority="high"` sits on the real hero image. Observed: it sat on a non-hero image.
- Effect observed: on a throttled 3G profile, time until scripts ran dropped noticeably; PageSpeed did not clearly move.

---

## 3. Test a throttled slow connection first

Fast-line testing hides loading gaps. Observed: loading placeholders were patched one spot at a time on a fast line; a slow-line visitor saw no placeholders and broken-looking images.

Method:
1. Private window, cache disabled, throttled to 3G.
2. List every loading state per section: images, videos, animated media, sections whose start state is set by a script, the opening animation.
3. Make each state deliberate, then re-test.

What was learned at 3G (observed):
- A placeholder script at body end arrived far too late. CSS and scripts that must apply from first paint go in **head**.
- Many lazy images started early and starved the HTML. Holding far-away images until the document finished parsing helped scripts start sooner.
- An animation waiting for `DOMContentLoaded` started very late; its short fallback revealed the page first. Start animations when their element exists, with a generous fallback.
- A class added late caused a visible layout jump; add layout-affecting classes early.
- Placeholders must be visible in dark mode too (mix them from the text color).

---

## 4. Third-party fonts and libraries

- Elementor can load its own font stylesheets; disabling that and loading fonts once (self-hosted) reduced requests (observed).
- Fonts and libraries from third-party CDNs blocked first paint in a region where those CDNs are slow (observed, simulated by blocking the CDNs). Self-hosting or inlining critical fonts and libraries fixed it, at the cost of a larger HTML file.
- If you keep a CDN script, pin the version and use Subresource Integrity.

---

## 5. Layout stability

- Give images width and height (or an aspect ratio) so space is reserved.
- Media that appears later (video) should hold its final aspect ratio from the start.
- Set section start states in CSS before scripts arrive, so they do not jump when scripts take over.

---

## 6. Motion and runtime cost

- Animate `transform` and `opacity`. Transitions on width, height, box-shadow, or border force layout every frame.
- Several simultaneous `backdrop-filter: blur()` elements dropped frames (observed). Use few.
- Pause animation loops (`requestAnimationFrame`) when their section is off screen.
- Before optimizing "jank", sample frame timing. Observed: a reveal at a steady 60fps felt janky because of an aggressive easing curve.
- Respect `prefers-reduced-motion` in every scripted animation.
- An intentional opening animation raises Speed Index. A preloader will not fix that (unverified reasoning). Decide whether the animation is worth it.

---

## Checklist

- [ ] `sizes` present on V4 images; hero has `fetchpriority="high"`
- [ ] Only above-the-fold images eager
- [ ] Tested logged out, throttled 3G, cache off, both themes
- [ ] Every loading state listed and handled; first-paint CSS in head
- [ ] Fonts and libraries not blocking first paint
- [ ] Median of three PageSpeed runs recorded per change
- [ ] No image quality traded for score without the owner's yes
