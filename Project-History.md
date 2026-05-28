# Project History

The site you see today started life as a **WordPress theme**. Its journey to the current state — plain static HTML, trilingual, deployed on Cloudflare Pages — happened in two phases: a conversion (pre-this-repo), and a cleanup (May 2026, in this repo).

## Phase 1: The WordPress era (pre-2026)

Originally, ezziclarity.ca was built as a custom WordPress theme called "Ezzi Clarity" (visible in the legacy theme metadata that lived in `style.css` until the May 2026 cleanup):

```css
/*
Theme Name: Ezzi Clarity
Version: 8.5.0
Text Domain: ezzi-clarity
*/
```

The theme was hosted on **WordPress.com**, which explains the leftover DNS records still pointing at `_spf.wpcloud.com` (the WordPress.com mail server) and the `_dmarc` record. These records authorize WordPress.com to send mail as `@ezziclarity.ca` — they made sense when the site lived there and don't make sense now.

The `8.5.0` version number suggests the theme had been iterated on substantially before the conversion. Version history before that point is not preserved in this repo.

## Phase 2: The static conversion (pre-this-repo)

At some point — before this Git repo was created — the WordPress theme was **converted to static HTML/CSS/assets**. The PHP and WordPress template files were stripped; what remained was:

- The compiled HTML for each page (every URL became its own `index.html`).
- The CSS file with its WordPress theme header preserved.
- The image assets.
- A small inline JavaScript snippet on each page for the mobile-nav drawer.

The conversion was documented in a short `README_STATIC.txt` at the repo root (later removed in the May 2026 cleanup):

> Ezzi Clarity static website build
>
> Upload the contents of this folder to your static host root.
> Entry points:
> - /index.html language gateway
> - /en/ English
> - /fr/ French
> - /ar/ Arabic
>
> This build was converted from the WordPress theme package into static HTML/CSS/assets. PHP and WordPress template files are not required.

The conversion preserved everything visible — copy, layout, design, asset paths — but inherited a few WordPress-era artifacts that didn't have any purpose in the static world.

## Phase 3: The first repo commit (~May 2026)

The static build was committed to a fresh GitHub repo as `Initial upload`. From that point forward, every change is in git history.

The initial commit included the language gateway, the three language trees with all 15 inner pages, the single `style.css`, the assets directory, the `_redirects` file, the `sitemap.xml`, the `404.html`, and the `README_STATIC.txt`.

Cloudflare Pages was connected to the repo around the same time, providing the auto-deploy pipeline that exists today.

## Phase 4: The May 2026 documentation pass

On **2026-05-28**, the repo was given a proper documentation surface (this is when Claude entered the picture as a collaborator). Specifically:

- `README.md` was authored as a human-facing project intro.
- `CLAUDE.md` was added with operating notes for AI-assisted development.
- A `docs/superpowers/` scaffold was created with `specs/` and `plans/` subdirectories.
- A `.gitignore` was added (the repo had none).
- The GitHub About panel was filled in (description, website link, topics tags).

None of this changed the visible site — it changed how the repo *reads* on GitHub and how future contributors (human and AI) can orient themselves.

## Phase 5: The May 2026 infrastructure pass

Same day. Two infrastructure issues were resolved:

1. **`www.ezziclarity.ca`** was returning HTTP 522 (Cloudflare reaching an unresponsive origin) because of a stale CNAME record from earlier domain setup. The CNAME was deleted from Cloudflare DNS, and `www.ezziclarity.ca` was added as a second Custom Domain on the Pages project. Both apex and www now serve identical content.

2. **DNS records were audited**. Three TXT records were identified:
   - The legacy SPF record (`_spf.wpcloud.com`).
   - The DMARC record (`p=none`).
   - The CNAME for www (the broken one).

   Only the CNAME was deleted at the time. The two TXT records (SPF and DMARC) were intentionally preserved pending the email-migration decision documented in the [Roadmap](Roadmap) — deleting them without a replacement could affect deliverability if mail was actively flowing.

## Phase 6: The May 2026 WordPress cleanup

Same day, after the user noticed mentions of WordPress remnants. Four kinds of artifacts were scrubbed:

### `style.css` theme metadata header

Removed:

```css
/*
Theme Name: Ezzi Clarity
Version: 8.5.0
Text Domain: ezzi-clarity
*/
```

Replaced with a generic banner:

```css
/* =============================================
   Ezzi Clarity — site stylesheet
   ============================================= */
```

### `class="static-site"` body marker

Every one of the 14 HTML pages had `<body class="static-site">` — a vestigial conversion marker. Zero CSS or JavaScript referenced it. Removed across all files in one sweep using `sed`.

### Orphan CSS selectors

`style.css` line 1241 had a multi-selector rule:

```css
.page-resources .service-card-body,
.page-en-services .service-card-body,
.page-fr-services .service-card-body,
.page-ar-services .service-card-body { min-height: 250px; }
```

The `.page-resources` part was active — that body class exists on the resources pages. The other three (`.page-en-services`, `.page-fr-services`, `.page-ar-services`) were never applied to any `<body>` in any HTML file. Dead selectors. Removed.

### `README_STATIC.txt`

The conversion note was obsolete now that `README.md` and `CHANGELOG.md` cover the same provenance. Deleted.

The cleanup commit was `b6377e3` ("Scrub WordPress remnants from the codebase"), touching 19 files (+211 / -213).

## Phase 7: The Wiki, ROADMAP, table-format updates

Final 2026-05-28 / early 2026-05-29 activity:

- `ROADMAP.md` was authored capturing email migration and the www-canonical-redirect items.
- README "Recent updates" was restructured from a bulleted digest into a `Date | Area | What changed` table.
- This Wiki was created as a long-form companion to the in-repo docs.

## What remains from the WordPress era

Despite the cleanup, two WordPress-era artifacts still exist:

1. **DNS records** — the `_spf.wpcloud.com` SPF and the `_dmarc` TXT record. These live in Cloudflare DNS, not in the repo. They affect email, not website rendering. They're listed in [Roadmap](Roadmap) for migration when email is set up on iCloud+ Custom Email Domain.

2. **The directory-per-page convention.** WordPress generates URLs like `/about/` (with a trailing slash, served by the directory's `index.html`). The static conversion preserved this — every page is a directory containing `index.html`, rather than a flat `about.html`. This isn't an artifact to clean; it's a legitimate URL structure choice that the current site continues to use. It pairs well with Cloudflare Pages' automatic trailing-slash handling.

## Why preserve this history?

A future reader (you, me, a contractor hired to maintain the site, a Claude session two years from now) might wonder:

- *"Why are there DNS records pointing at WordPress.com?"* — because the site started there.
- *"Why is the URL structure so directory-heavy?"* — because that's how WordPress generated URLs.
- *"Why does the README mention 'No PHP required'?"* — because someone once needed to clarify that.

This page exists so those questions have answers. The codebase itself is now WordPress-free at the file level; the historical context lives here.
