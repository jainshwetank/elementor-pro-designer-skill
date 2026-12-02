# SEO, Crawlers, and Accessibility: Elementor V4

How search engines, AI screeners, and assistive tech see an Elementor V4 page, and the checks that caught real problems.

---

## Audit the way a crawler sees it

Never judge from your own logged-in browser.

```bash
# Same page as different agents, logged out
curl -sL -A "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X)" https://example.com/ -o phone.html
curl -sL -A "Googlebot" https://example.com/ -o google.html
curl -sL -A "GPTBot" https://example.com/ -o gptbot.html
curl -sL -A "ClaudeBot" https://example.com/ -o claudebot.html
wc -c *.html                               # identical sizes = no accidental cloaking
```

Then strip tags and read the text. If a section reads empty, non-rendering crawlers and AI screeners see it empty too.

**Static audits can be wrong the other way.** Labels and roles added by script do not appear in curl output. Observed: an HTML-only audit flagged unlabelled buttons that a script labelled at load. Before acting on an HTML-only finding, check the rendered DOM.

---

## Content must exist in the served HTML

- **JS-built content can read empty.** Observed: a section built entirely by a script was judged "an empty section" by an AI-readability audit. Fixes: real alt text, a screen-reader description, a `<noscript>` fallback, and an `aria-label` on the section.
- **Prefer Elementor widgets over JS strings for real content.** Content in hidden Elementor containers (modal panels, tabs) is in the HTML at load and was read by a curl text extraction (observed). Content assembled from strings in a script is not.
- **Lazy images and hidden content.** Keep a real `src` in the served HTML. A script that moves `src` into a data attribute at runtime is fine for raw-HTML crawlers only if the served HTML still has it; check rendered output too (unverified for rendering crawlers).

---

## The head

- **One `<title>`, one owner.** Observed: a head snippet printed a second `<title>` alongside WordPress's. WordPress's won, so the snippet title was dead weight, and an old variant lived on in `og:title`. Let WordPress (or one SEO plugin) own the title. Check the rendered `document.title` and OG tags, not the snippet you wrote.
- **Open Graph image:** 1200 x 630 with a centered safe area, plus `og:image:width`, `og:image:height`, and alt text (`og:image:alt`, `twitter:image:alt`). Verify in a preview inspector and in the apps people actually paste links into. WebP OG images may not be read by every unfurler; a JPG or PNG fallback is safer (unverified).
- **JSON-LD** (for example `Person` and `WebSite`) can go in a head Custom Code snippet; it is just a script tag. Validate it.
- **Visible copy versus meta:** if they say different things on purpose, record the decision so a later audit does not "fix" it back.

---

## Server-side items Custom Code cannot handle

Elementor Custom Code only injects into pages. These need a PHP snippets plugin, the host, or a child theme:

- `/llms.txt` (serve as plain text with Markdown links; observed, a checker passed only after links were Markdown)
- Security headers, hiding the REST users route, removing generator tags
- A real `/favicon.ico` file (observed: a PHP redirect never ran because the server cache answered `.ico` first)

---

## robots.txt and the index

- **Do not disallow `/wp-includes/`.** Search engines need those scripts and styles to render the page. Observed in a hand-written robots.txt.
- **Name AI crawlers explicitly** if you want AI screening, and check the agent names are current (one common name had been retired).
- **robots.txt does not remove pages from the index; noindex or unpublishing does.**
- **List every public URL before launch:** sitemap, attachment pages, author archives, users sitemap. Observed: the MCP sandbox page (placeholder headings), an old page with retired copy, an author archive that exposed the admin login name, and many media attachment pages were all indexable. Fixes: sandbox and old pages to draft, attachment pages off, users sitemap removed, author archives redirected.

---

## Heading structure

- **One visible h1.** Observed: an opening headline was built from three Heading widgets, each an h1, so screen readers announced three headings for one sentence. Merge into one Heading widget.
- **Elementor's Heading widget strips `span` classes from its inner HTML** (observed, Elementor Pro 4.x, 2026). For inline emphasis inside one heading, use `<strong>` or `<b>` and style it through a class or token mapping.
- **Overlines, step labels, and eyebrows are paragraphs,** not headings. Set the tag in General > HTML Tag.
- **Paragraph-length text is not an h3.** Long panel text set as headings breaks the outline.
- A second h1 inside a hidden alternate layout is a known tradeoff; record the decision if you accept it.

---

## Landmarks, names, and the skip link

Observed (Elementor Pro 4.x, 2026): the Elementor full-width page template dropped the element with `id="content"`, so the theme's skip link pointed nowhere and desktop had no `<main>` landmark.

Check after choosing a page template:
- [ ] The skip link target exists and receives focus (`tabindex="-1"` on the target)
- [ ] There is exactly one `main` landmark (General > HTML Tag: Main on the outer Flexbox, or set by script on the page wrapper as the observed fix did)
- [ ] Icon-only links and buttons have accessible names (observed: footer links read as "X", "IG", "LI")
- [ ] Repeated buttons ("Learn more") have distinct names
- [ ] Section labels set through General > Attributes (`aria-label`) actually appear on the live page (attributes did not always persist on some widgets)
- [ ] Decorative images and marks are `aria-hidden` or have empty alt

---

## Keyboard and dialogs

Custom overlays built with Custom Code need explicit work:
- `role="dialog"`, `aria-modal="true"`, focus moved in on open and returned on close, Tab kept inside, Escape closes.
- If focus sits on a close button inside a scrollable overlay, arrow and page keys may need forwarding to scroll.
- A fake link (`<a href="#">`) that opens a panel should be a button.
- Every hover-only reveal needs a keyboard equivalent (focus or Enter/Space).
- A visible `:focus-visible` ring site-wide.
- `prefers-reduced-motion` respected in every scripted animation.

Do a manual tab-through of every overlay. Automated checks did not cover focus trapping in the observed build.

---

## Contrast

Covered in references/color-and-contrast.md. Lighthouse's last remaining contrast flag in the observed build was a decorative logo mark, fixed with `aria-hidden`.

---

## Checklist

- [ ] Logged-out curl per agent: real content present, no cloaking
- [ ] One title source; OG tags and image verified in real unfurlers
- [ ] robots.txt does not block `/wp-includes/`; test, sandbox, attachment, author pages not indexable
- [ ] One h1; labels as paragraphs; no split headings
- [ ] Skip link, `main` landmark, accessible names checked on the live page
- [ ] Overlays keyboard-tested by hand
