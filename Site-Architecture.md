# Site Architecture

Plain static HTML, one global stylesheet, three parallel language trees. This page lays out the structure so anyone editing for the first time can find their way around without breaking the symmetry.

## High-level layout

```
/                              ← Repo root = site root
│
├── index.html                 ← Language gateway (3 buttons, picks EN/FR/AR)
├── 404.html                   ← Static 404 page
├── _redirects                 ← Host-level path redirects (Netlify/Pages syntax)
├── sitemap.xml                ← Hand-maintained sitemap
├── style.css                  ← Single global stylesheet (~1734 lines)
│
├── assets/
│   └── images/                ← Shared image assets across all languages
│
├── en/                        ← English tree
│   ├── index.html             ← Home
│   ├── about/index.html
│   ├── consulting/index.html
│   ├── books/index.html
│   ├── resources/index.html
│   └── contact/index.html
│
├── fr/                        ← French tree (translated URL slugs)
│   ├── index.html             ← Accueil
│   ├── a-propos/index.html
│   ├── conseil/index.html
│   ├── livres/index.html
│   ├── ressources/index.html
│   └── contact/index.html
│
└── ar/                        ← Arabic tree (RTL layout)
    ├── index.html             ← الرئيسية
    ├── about/index.html
    ├── consulting/index.html
    ├── books/index.html
    ├── resources/index.html
    └── contact/index.html
```

Six pages per language × three languages = **18 localized pages**, plus the gateway and 404 = **20 HTML files total**.

## The language gateway

The root `/index.html` is a single decision point. It shows the Ezzi Clarity wordmark, a short tagline, and three buttons:

- **English** → `en/index.html`
- **Français** → `fr/index.html`
- **العربية** → `ar/index.html`

It deliberately doesn't try to auto-detect the visitor's language. Visitors choose, then their browser remembers (via normal history). The page is intentionally short — it's not the marketing site, it's a doormat.

## The three trees

Each language tree is structurally identical: a home page (`/<lang>/index.html`) plus five inner sections, each with its own `index.html`. Inner section URLs always end in `/`, never `.html`, because the directory's `index.html` is served at the bare path.

### URL slug differences

This is the **single most error-prone thing** about editing this site. The three trees do *not* share URL slugs.

| Section | English | French | Arabic |
|---|---|---|---|
| Home | `/en/` | `/fr/` | `/ar/` |
| About | `/en/about/` | `/fr/a-propos/` | `/ar/about/` |
| Consulting | `/en/consulting/` | `/fr/conseil/` | `/ar/consulting/` |
| Books | `/en/books/` | `/fr/livres/` | `/ar/books/` |
| Resources | `/en/resources/` | `/fr/ressources/` | `/ar/resources/` |
| Contact | `/en/contact/` | `/fr/contact/` | `/ar/contact/` |

Notice:

- **About** is `a-propos` only in French. Arabic keeps the English slug `about`.
- **Consulting** is `conseil` only in French. Arabic keeps `consulting`.
- **Books** is `livres` only in French. Arabic keeps `books`.
- **Resources** is `ressources` only in French. Arabic keeps `resources`.
- Only **contact** is identical across all three languages.

When adding a cross-language link from any page, you must look up the destination slug, not assume it.

### Old `services` paths — 301 redirects

The Consulting pillar was formerly at `/en/services/`, `/fr/services/`, `/ar/services/`. Those paths now return **301 redirects** to the canonical Consulting URLs via rules in `_redirects`:

```
/en/services    /en/consulting/        301
/fr/services    /fr/conseil/           301
/ar/services    /ar/consulting/        301
/en/services/*  /en/consulting/:splat  301
/fr/services/*  /fr/conseil/:splat     301
/ar/services/*  /ar/consulting/:splat  301
```

There is also a short-path rule: `/services → /en/consulting/ 301`. Any bookmarked or externally linked `/services` URL is transparently forwarded.

## Right-to-left (RTL) for Arabic

Arabic pages declare `<html lang="ar" dir="rtl">`. The browser then mirrors the layout: text flows right-to-left, the nav reads right-to-left, the page reads right-to-left.

One deliberate exception: the **language switcher** (`.lang-switch` block in the header) has an inline `dir="ltr"` override on Arabic pages so the `EN / FR / AR` pills stay in left-to-right order even within the otherwise-RTL page. This is intentional — the language codes themselves don't have an Arabic order, and forcing them to mirror would be confusing.

## The relative-path depth problem

`style.css` and `assets/images/` live at the repo root. Every HTML file has to reach them with `..` segments, and the segment count depends on the file's depth:

| File depth | Example path | How to reach `style.css` | How to reach `assets/images/foo.png` |
|---|---|---|---|
| Root (0) | `/index.html`, `/404.html` | `style.css` | `assets/images/foo.png` |
| Language home (1) | `/en/index.html` | `../style.css` | `../assets/images/foo.png` |
| Language subpage (2) | `/en/about/index.html` | `../../style.css` | `../../assets/images/foo.png` |

If you move a page or create a new subpage, **recalculate every `href` and `src` in that file**. This applies to the stylesheet link, favicon links, and every reference to `assets/`.

When troubleshooting "why is this page unstyled?" or "why is this image broken?" — the relative-path depth is the first thing to check.

## Per-language attributes on `<html>`

```html
<!-- English -->
<html lang="en">

<!-- French -->
<html lang="fr">

<!-- Arabic -->
<html lang="ar" dir="rtl">
```

The `lang` attribute is important for:

- **Accessibility** — screen readers pick the correct pronunciation/voice.
- **Search engines** — they understand the page is in that language.
- **Browser features** — spellcheck, translation prompts, etc.

The `dir="rtl"` attribute on Arabic flips the layout. Preserve all three on edits.

## Per-language `aria-label` text

The brand link's `aria-label` is translated per language:

- English: `aria-label="Ezzi Clarity — Home"`
- French: `aria-label="Ezzi Clarity — Accueil"`
- Arabic: `aria-label="إيزي كلاريتي — الرئيسية"`

Other `aria-label` strings follow the same pattern (e.g. `aria-label="Main navigation"` / `aria-label="Navigation principale"` / `aria-label="القائمة الرئيسية"`). Preserve the translation when editing.

## Mobile navigation

Every page has a small inline `<script>` block at the end of `<body>`. That block contains **two behaviors**, both duplicated across every page rather than externalized:

1. **Mobile-nav drawer toggle** — hamburger click opens the `.mobile-nav` drawer; `Escape` closes it.
2. **Scroll-reveal IntersectionObserver** — adds `.is-visible` to `.reveal` elements as they enter the viewport. The reveal is gated behind `prefers-reduced-motion`: users who prefer no motion get a static experience with no class toggling.

Both are duplicated per page by convention (not extracted to a shared `script.js`). When either behavior changes, the change must propagate to every HTML file. The duplication is intentional: there's no build system, no JS bundler, no concept of a shared script include. Adding one would require a build pipeline this project doesn't have.

## The shared assets directory

`/assets/images/` holds every image used on the site — logos, hero illustrations, photographic backgrounds, the Arva portrait, the favicon, the OpenGraph share card, etc. There are 28 image files as of the most recent count.

Filenames are descriptive: `hero-ecosystem.png`, `services-institution.png`, `resources-experiential-1.png`, etc. Add new images here, and reference them from any language tree using the appropriate `../` or `../../` prefix.

## The newsletter pattern (not used yet)

The site does **not** currently have a newsletter signup. If you ever add one, the pattern from sibling project `awonderfullife` is the reference — a `<div class="newsletter">` with a Buttondown-style form. The CSS in `style.css` already has `.newsletter` rules from the WordPress theme era; they're harmless until referenced by HTML.

## Sitemap and redirects

Two auxiliary files at the root:

- **`sitemap.xml`** — hand-maintained. Lists all 20 canonical URLs (18 language pages + gateway + 404-equivalent). If you add or remove a page, update this file by hand.
- **`_redirects`** — Cloudflare-Pages/Netlify syntax. Maps short paths (e.g., `/about`) to the canonical English version (`/en/about/`), and provides 301 redirects from the old `/services` paths to the current `/consulting` paths. Useful when the practice shares a short link.

Both are simple text files and easy to edit.

## File-by-file responsibility

| File | Responsibility |
|---|---|
| `/index.html` | Language gateway, no nav or hero, just the three buttons |
| `/404.html` | Static "Page not found" with a link back to English home and to the gateway |
| `/style.css` | All styling, all components, responsive rules, no language-specific overrides |
| `/sitemap.xml` | Search-engine sitemap, hand-edited |
| `/_redirects` | Host-level path redirects |
| `/<lang>/index.html` | Language home page — full nav, hero, trust bar, service overview, etc. |
| `/<lang>/<section>/index.html` | Inner page (about, consulting, books, resources, contact) |

Every file is hand-written HTML. There is no template engine, no partials, no shared header file. Headers and footers are duplicated per page. When changing the nav or footer, change every page.
