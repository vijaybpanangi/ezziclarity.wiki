# Editing Workflow

There is no CMS, no admin panel, no content management UI. To edit the site you open HTML files in a text editor, change them, and push to `main`. Cloudflare Pages picks up the push and redeploys in ~30 seconds.

This page is the practical guide to doing that without breaking things.

## The single thing to internalize

**Most changes must be applied to three files** — the same edit in the English, French, and Arabic versions of the page. There is no string-extraction layer, no shared template, no automated translation. Translations live inline in the HTML.

If you change a sentence on `en/about/index.html`, the equivalent change must also land on `fr/a-propos/index.html` and `ar/about/index.html`. Forgetting one creates inconsistency between languages.

When you add or rename a page, it's three (or four — including the language gateway, sitemap, and `_redirects` — see below).

## Day-to-day: editing existing copy

1. Open the page in the language tree where you want to change copy (e.g., `en/about/index.html`).
2. Make the edit. Don't touch the surrounding markup unless intentionally.
3. Open the parallel pages (`fr/a-propos/index.html`, `ar/about/index.html`).
4. Apply the translated equivalent of your change on each.
5. Preview locally: `python3 -m http.server 8000` from the repo root, open <http://localhost:8000/en/about/>, then the FR and AR variants.
6. Commit with a descriptive message: `Update "What Working With Us Feels Like" copy on About pages`.
7. Push to `main`. Cloudflare rebuilds.

If the change is purely English (e.g., fixing a typo only in EN), say so in the commit message so a future reader knows the FR/AR variants intentionally don't carry the same edit.

## Adding a new page within an existing language

Say you want to add `/en/case-studies/`. The recipe:

### Step 1 — Create the file

Create `en/case-studies/index.html`. Easiest method: copy an existing inner page (e.g., `en/consulting/index.html`) and modify.

### Step 2 — Fix the relative paths

The new page is at depth 2 (`en/case-studies/index.html`), so:

- Stylesheet: `<link rel="stylesheet" href="../../style.css">`
- Favicon: `<link rel="icon" href="../../assets/images/favicon.svg" type="image/svg+xml">`
- Images: `<img src="../../assets/images/whatever.png">`
- Internal links: `<a href="../index.html">Home</a>`, `<a href="../about/index.html">About</a>`, etc.
- Cross-language links in the `.lang-switch`: `<a href="../../fr/case-studies/index.html">FR</a>` etc. (if FR exists; see Step 4).

### Step 3 — Update the nav on every other page in the language tree

Every existing page in `/en/` has a `.main-nav` and a `.mobile-nav-links` block. If you want case-studies to appear in the nav, add the link to:

- `en/index.html`
- `en/about/index.html`
- `en/consulting/index.html`
- `en/books/index.html`
- `en/resources/index.html`
- `en/contact/index.html`

Both the desktop nav (`<nav class="main-nav">`) and the mobile nav (`<div class="mobile-nav">`). On the case-studies page itself, mark the nav link active with `class="nav-link nav-active"`.

### Step 4 — Create the parallel pages in FR and AR

Add `fr/etudes-de-cas/index.html` (translated slug) and `ar/case-studies/index.html` (slug shared with EN, content translated, `<html lang="ar" dir="rtl">`).

Each parallel page needs the same nav updates as Step 3, applied to its own language tree.

### Step 5 — Update auxiliary files

- **`sitemap.xml`** — add `<url><loc>/en/case-studies/</loc></url>` and the FR + AR equivalents.
- **`_redirects`** — optionally add `/case-studies /en/case-studies/ 301` so the short path works.

### Step 6 — Update the language switcher on every related page

The `.lang-switch` block in the header of `en/case-studies/index.html` should link to `../../fr/etudes-de-cas/index.html` and `../../ar/case-studies/index.html`. The reverse links must exist on those parallel pages.

### Step 7 — Preview, commit, push

Use the local preview server to click around the nav, hit the new page from each language, switch languages, and verify nothing 404s.

It is a lot of touchpoints for one new page. There's no way around it in this architecture; the upside is that the deployed site has zero build dependencies and is dead-simple to host.

## Adding a new language

Substantially more work than adding a page. The recipe:

1. **Decide the URL slugs** for each section in the new language. Match the convention: if the language has natural translations, use them; otherwise mirror the English slugs (as Arabic does).
2. **Copy a complete tree** (e.g., `cp -r en/ es/` for a Spanish version).
3. **Translate every visible string** — page titles, meta descriptions, OpenGraph titles, headings, body copy, nav labels, CTA buttons, footer copy.
4. **Update the `<html>` tag** — `<html lang="es">` (and `dir="rtl"` if the language is RTL).
5. **Adjust the `.lang-switch`** on every page in every language to add the new option (4 pills now: EN / FR / AR / ES).
6. **Adjust the language gateway** at `/index.html` to add a fourth button.
7. **Update `sitemap.xml`** with the 5 new URLs.
8. **Optionally update `_redirects`** if you want the short paths to point to a different default.
9. **Update repo documentation** — `README.md`, `CLAUDE.md`, `CHANGELOG.md` should all mention the new language.

A four-language site is a meaningful expansion. Plan it deliberately.

## Removing a page or language

The mirror of adding. Same checklist in reverse: remove the file, remove from the nav on every sibling page (in every language), remove from sitemap, remove from `_redirects`, remove from the language switcher.

After removing, do a search across the codebase for the removed path (`grep -rln 'case-studies' .`) to catch any lingering references. Cloudflare Pages will serve the removed URL as 404 once the build redeploys.

## Editing the design

`style.css` is one file. Open it, find the section banner comment for the area you want to change (e.g., `/* HERO */`, `/* SERVICE CARDS */`), edit, save. Re-preview.

If you find yourself wanting to add page-specific styling, prefer a body-level class (e.g., `body class="page-resources"`) and scope rules to it — the resources page already uses this pattern. Inline `<style>` blocks are not used and shouldn't be introduced.

Design tokens (color palette, spacing, radius, glass surfaces, the gradient wash, etc.) and component class names are documented on the [Design System](Design-System) wiki page. Consult it before introducing new values — the token names (`--sky`, `--peach`, `--ink-muted`, `--glass`, etc.) are the vocabulary of the stylesheet.

For **substantial design changes** — new components, layout reworks, visual direction shifts — use the brainstorm → spec → plan → execute workflow documented in `docs/superpowers/` and on the [AI-Assisted Development](AI-Assisted-Development) wiki page. Specs live in `docs/superpowers/specs/` and plans in `docs/superpowers/plans/`.

## Editing JavaScript

The only JavaScript on the site is the inline mobile-nav drawer toggle, duplicated at the bottom of every page's `<body>`. If you change its behavior:

1. Update the script in one page.
2. Test it works.
3. Replicate the change to **every other HTML file**.

This is mildly painful but the alternative (extracting to a shared `script.js`) would require a build step or a `<script src>` reference from every file — same maintenance burden, less robust.

## Common pitfalls

- **Wrong number of `../`** — the most common breakage. Stylesheet not loading? Image broken? Count `../` segments.
- **Mismatched slugs across languages** — pasted a French nav block into an Arabic page; now the AR nav links to `a-propos/`. Cross-check with the slug table on the [Site Architecture](Site-Architecture) page.
- **Forgot to update the language switcher on the new page** — the page loads, but clicking "FR" goes to the FR home instead of the FR equivalent of that page.
- **Forgot `<html lang>` or `dir`** — the page still works but accessibility and search-engine signals are wrong. Always double-check those attributes.
- **Updated EN but forgot FR/AR** — the most subtle. Site looks fine to an English visitor, looks stale or inconsistent to others.
- **Smart quotes accidentally replaced with straight quotes** (or vice versa) by an editor's auto-formatting. The site uses smart quotes (`'`, `"`, `"`) in copy. Disable auto-quote-replacement in your editor if you can.

## Working with Claude on changes

For anything non-trivial — multi-page restructures, design system tweaks, adding language navigation, etc. — use the brainstorm → spec → plan → execute workflow documented at [AI-Assisted Development](AI-Assisted-Development). The high-level: Claude proposes the design as a spec, you approve, Claude plans the implementation as bite-sized tasks, then executes one task at a time with review checkpoints.

For copy edits and small tweaks, just describe what you want and let Claude make the change across all three language trees. Always preview before pushing.
