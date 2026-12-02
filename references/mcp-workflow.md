# Elementor MCP and AI Workflow

How to let an AI tool edit an Elementor V4 site without losing work, and the mistakes AI assistants kept repeating.

---

## The connection

Elementor exposes its editor abilities (pages, elements, classes, variables, publishing, revisions) to AI tools over MCP. Tool names, endpoints, and behavior changed during 2026: one site-specific server described itself as a legacy endpoint and pointed to a default MCP adapter server (observed, late 2026). On connecting, read the server's own instructions and tool list rather than assuming names from an older session.

If the connection fails, do not block on it. Work from the code, screenshots, and panel descriptions the user provides, curl the public page, and give panel instructions.

---

## Safe editing loop

1. **Sandbox first.** Run write tests on a draft sandbox page, with a dry run if the tool offers one. Never test on the live home page. Keep the sandbox in draft: observed, a published sandbox with placeholder headings got into the sitemap.
2. **Read what is installed** before proposing a change: the page structure, the class CSS, the snippet body. Do not rebuild from memory.
3. **Two independent backups before publishing** to a live page: an MCP structure snapshot plus an Elementor template export. For Custom Code, a copy of every snippet body you will touch (snippets have no revisions).
4. **Make the change.**
5. **Log the undo revision** and the original value for each element edit, so rollback is one step.
6. **Verify where visitors see it** (below).
7. **Check what should have stayed the same,** not only what you changed.
8. **Publish deliberately,** after the user agrees and a backup exists. Purge caches. Check logged out.

---

## Stale reads and preview links

Observed (Elementor MCP, 2026):
- A page-structure read on the sandbox returned an older version after Save Draft, and once reported the page as "not built with Elementor".
- Preview links rendered a stale autosave revision.
- On a published page, writes were staged and the preview link showed the published version, not the staged edit. Staged content could not be previewed before publishing.

Rules:
- An MCP read-back is not proof that a write worked or failed. Check the editor, or the public page in a private window after publishing.
- Never retry a write because a read looked wrong. You may apply it twice.
- When reads are stale, apply one full composition replace instead of a chain of small element edits that each depend on a correct read.

---

## Classes and variables through MCP

- Class and variable edits are site-wide. Count usages first (references/classes-and-variables.md).
- **Replace versus patch.** Patch merges the properties you send; replace overwrites everything stored for that breakpoint. Observed: a patch with two longhand properties dropped the stored `padding` shorthand on a class used by three panels. For shorthand-heavy classes, use replace with the full declaration list, then diff the rendered class CSS against the backup.
- Class priority (which stacked class wins) can be reordered through MCP as well as in Class Manager.
- Variables can be created and edited through MCP; older advice that agents cannot touch Variables Manager is out of date.
- Known gaps (observed once each): gradients in `background-image` and custom easing curves did not survive the class parser; an unsupported nested selector was saved as literal custom CSS; a variable-based column gap did not save; legacy V3 widgets on the page were read-only through MCP (edit those in the editor).
- After publishing a header or footer through MCP, confirm its CSS file regenerated (observed once: it needed an editor save).

---

## Fix the setting before rewriting code

Diagnose, then lead with the one-field fix: a snippet's priority or location, a class order, a panel value. Offer code changes only as an optional follow-up. Observed: a snippet failed only because its priority was the default 1; the assistant shipped a code rewrite as well, and the user pointed out that naming the setting would have been enough.

---

## Browser automation: DOM facts yes, feel no

A browser automation tool (for example Claude in Chrome) is good for:
- Computed styles, token values, contrast ratios
- Counting class usages, finding overlapping elements
- Checking run-once guards and console errors

It is weak or misleading for:
- Animation feel (a background tab reports `document.hidden`, which froze an animation library's ticker; observed)
- True viewport behavior (minimum window widths; observed)
- Speed (use throttled real loads and PageSpeed medians)
- Full stylesheet scans: cross-origin sheets are unreadable, so "rule not found" may be wrong (observed: an "underline is gone" claim)
- Global name collisions in injected test code (observed: a test variable named `top` collided with `window.top`)

Console prototyping: two or three live injections, then write the deployable snippet and let the user test. Each extra injection adds state the real page will not have.

---

## Source of truth

- The live page and live snippets are what is shipped. Local copies are a record that can lag; say when you are reading a local copy.
- Observed: a cache-busted curl of the live page found a snippet edited by hand after the local record was last synced.
- When the user has made a decision, work within it. Do not re-argue it without new evidence.

---

## Repeated AI mistakes, and what prevented each

Each of these happened more than once across one V4 build (observed, 2026).

| Mistake | What it broke | What prevented it |
|---|---|---|
| Reparenting containers (moving a panel into a script-built overlay shell) | The CSS cascade and stacking; four script versions failed | Apply `position: fixed` in place; keep overlay parts inside the page wrapper. Later work duplicated new elements and moved the copies, with no containers reparented. |
| Custom CSS or a new site-wide snippet where classes, variables, a native widget, or the section's own snippet would do | Maintainability; a custom hamburger was written before the Nav Menu widget was suggested | The decision guide; styling moved into classes |
| px values and per-breakpoint spacing overrides | Fluid tokens replaced by fixed values on phone | Hard rule: tokens and rem; overrides for structure only; speak in token names |
| Hardcoded colors or panel color variables on theme-aware elements | Light cards on a dark page | The token layer; panel color fields left empty |
| Editing a shared class without auditing usages | An unrelated display headline lost its color | Count usages on every page first; split modifiers by use |
| Flagging intentional design as a bug | Repeated false reports in audits | Ask whether it is deliberate; check the live page; record accepted decisions where audits will read them |
| Blind fixes for device-only bugs | Four shipped and removed attempts | Ask device, OS version, appearance, screenshot first |
| Reporting "done" after checking only the new values | A class lost padding; loading states had gaps | Diff against the backup; test the full state list |
| Rewriting code when a setting was wrong | Wasted review time | Check priority, location, class order first |
| Pushing back with evidence that does not cover the claim | Withdrawn objections to deliberate choices | Check the evidence covers the claim; ask for missing context |

---

## Handing work back

- Panel instructions in the standard format, tab order, class versus local labelled.
- Snippet edits as the full body, or exactly which parts to replace and which to keep.
- What you verified and how (editor, live page, console, device), and what you could not verify.
- Which step needs a backup or a publish, and who does it.
