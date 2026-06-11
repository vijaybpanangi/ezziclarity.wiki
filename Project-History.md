# Project History

The site you see today is the product of roughly six months of evolution across multiple eras and two AI collaborators. This page is the integrated history.

> **Update note (2026-05-28, revised four times; sixth revision 2026-06-11).** This page was rewritten four times on 2026-05-28 as Vijay surfaced progressively more primary-source material — the early-December 2025 stand-in code, the Dec 28, 2025 WordPress theme PHP templates, the Liquid Glass theme CSS (clarifying **light-mode**, **Apple system fonts (SF Pro)**, internal version **`1.3.0`**, text domain `ezzi-clarity-liquid-glass-staging-v4`), and the full **WordPress theme `Ezzi Clarity v3.0.0`** live on April 6, 2026 (closing most of the previously-≈approximate Jan–Apr 2026 gap). A fifth pass added the two-pillar restructure (2026-06-08). This sixth revision (2026-06-11) adds the Soft Modern redesign and a historically significant correction about the v8.5 era's actual on-screen appearance.

## Sources and certainty

Statements on this page are tagged so a reader can tell which is which:

- 🟢 **Primary source** — confirmed against source code preserved in this repo: the [early-Dec 2025 stand-in](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin), the [Dec 28, 2025 WordPress "Liquid Glass" staging v4 theme](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4), or the [April 6, 2026 WordPress `Ezzi Clarity v3.0.0` theme](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2026-04-06-wordpress-v3-0-0).
- ✅ **Verified** — confirmed against the current live site, current DNS, current git history.
- ≈ **Approximate** — reconstructed from a ChatGPT collaboration log (provided 2026-05-28). Plausible but not independently verifiable.
- ⚠ **Inferred** — best-guess context filling gaps. Treat as background, not as canonical record.

---

## Q4 2025 — Project origin and incorporation

🟢 **Primary source.** Both Dec 2025 archives carry the same legal anchors:

- **Full legal name:** Ezzi Clarity Educational Consulting Services Inc.
- **Jurisdiction:** Incorporated under the laws of British Columbia, extra-provincially registered in Ontario.
- **Ontario Corporation Number:** 1001423284.
- **Head Office (BC):** 650 West Georgia Street, Suite 2110, Vancouver, BC V6B 4N8.
- **Principal Place of Business (ON):** 180 Northfield Drive West, Unit 4, 1st Floor, Waterloo, ON N2L 0C7.
- **Domain:** `ezziclarity.ca` registered through Cloudflare Registrar.
- **Email:** `info@ezziclarity.ca`.

### The founder (corrected)

🟢 The Dec 28 WordPress source confirms biographical specifics that the early-Dec stand-in and the ChatGPT log had left vague or got wrong:

- **Full name:** **Arva Yusuf Ezzi** *(middle name confirmed)*
- **Credentials:** MEd from OISE, University of Toronto
- **Prior institutional roles:** University of Toronto and York University — academic departments, student success units, experiential learning teams
- **Languages fluent:** **English, Arabic, Hindi, Urdu, Gujarati** (five languages)

The earlier ChatGPT-sourced claim of "intermediate French" was confabulation — French is not in Arva's language list. The ChatGPT log also missed Urdu.

---

## Early December 2025 — The static stand-in

🟢 **Primary source.** All source files preserved at [`docs/archive/2025-12-static-standin/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin).

The **first production version** of `ezziclarity.ca` was a single-language English-only static site, explicitly framed as transitional. Every page carried a yellow banner reading:

> *"This is a temporary stand in site while our full Ezzi Clarity website is being built. A more complete version will be launching here soon."*

The stand-in's framing was **family-services-oriented (B2C)**:

| Element | Dec early 2025 value |
|---|---|
| **Tagline** | *"Less Noise. More Signal."* |
| **Audiences** | Students · Parents & Families · Adult Learners |
| **Voice** | "Cut through vague advice, crowded options, and guesswork. No drama, no gimmicks." |
| **Fonts** | Inter (body) + Playfair Display (headings) |
| **Palette** | Sky blue `#0ea5e9` → Indigo `#6366f1` gradient |
| **Dark mode** | Yes — full `prefers-color-scheme: dark` block |
| **Languages** | English only |
| **Services** | Clarity Session · Pathway Planning Package · Application & Documentation Support · Workshops & Group Sessions |

This is **not** the institutional consulting practice the site would soon become.

---

## Late December 2025 — The WordPress "Liquid Glass" theme (staging v4)

🟢 **Primary source.** All theme template files preserved at [`docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4).

By **December 28, 2025** — only ~3 weeks after the stand-in's launch — a custom WordPress theme called **Ezzi Clarity – Liquid Glass (Staging v4)** was already in production-staging. From the CSS header (lines 28-34 of `style.css`):

```
Theme Name: Ezzi Clarity – Liquid Glass (Staging v4)
Theme URI: https://ezziclarity.ca/
Author: Ezzi Clarity
Description: Liquid Glass staging theme packaged for WordPress.com compatibility.
Version: 1.3.0
Text Domain: ezzi-clarity-liquid-glass-staging-v4
```

So the theme's actual `Version` was **`1.3.0`**. The "Staging v4" is a *branch/cycle label* in the theme name, not the version number. The text domain `ezzi-clarity-liquid-glass-staging-v4` is also different from the legacy `ezzi-clarity` text domain found in the eventual static `style.css` (which carried `Version: 8.5.0` until the May 2026 cleanup) — strong evidence that two text-domain identities existed in parallel or sequentially.

This era reveals a **major pivot** that happened astonishingly fast:

### The B2C → B2B pivot is complete

The audience framing in this WordPress iteration is the same as the **current site** (not the same as the stand-in 3 weeks earlier):

- **Students** — domestic and international, navigating Canadian academic systems
- **Institutions** — universities and colleges
- **Employers** — engaging early-career talent

Three service tiers — **Institutional Services**, **Student Services**, **Employer Services** — each with dedicated cards, illustrations, and bullet lists. This is the positioning the site has carried ever since.

### "Less Noise. More Signal." was still the tagline

The Dec 28 homepage H1 is still `<h1>Less Noise. More Signal.</h1>`. The tagline-replacement to "Clear paths. Confident decisions." happened later than this WordPress era. ChatGPT's claim that the earlier tagline existed was correct; the timing of its replacement was further along the timeline than the log suggested.

### Typography was effectively Apple system fonts (SF Pro), with Roboto as fallback

This is a subtle one that took the CSS itself to reveal. The Dec 28 `header.php` enqueues Roboto:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,500;0,700;1,400&display=swap" rel="stylesheet">
```

And the top of `style.css` opens with a Roboto declaration:

```css
body { font-family: "Roboto", system-ui, -apple-system, ...; }
h1, h2, h3, h4, h5, h6 { font-family: "Roboto", ...; }
```

But further down in the same stylesheet (in the `GLOBAL BACKGROUND & TYPE` section), there's an **overriding declaration**:

```css
html, body {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text",
               "Helvetica Neue", Arial, sans-serif;
}

h1, h2, h3, h4 {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display",
               "Helvetica Neue", Arial, sans-serif;
}
```

Because CSS cascades and the later rule wins for same specificity, the **effective typography on Apple devices was SF Pro Text / SF Pro Display** — Apple's system fonts. Roboto only rendered as a fallback on non-Apple platforms (or when SF Pro wasn't available locally).

This explains the "Apple keynote compositional influence" in the design — it wasn't just a visual cue; the typography was literally Apple's own system fonts.

(Whether the Roboto-at-top declaration was an intentional fallback layer or a leftover from an earlier Roboto-first iteration that wasn't fully cleaned up isn't recorded. Either way, Apple's stack won the cascade.)

### "Liquid Glass" was light-mode, not dark — and the design system is preserved

🟢 The full stylesheet is now in the archive. The CSS confirms the Liquid Glass direction was **light-mode**, not dark-mode (ChatGPT's earlier framing of "dark accents" was incorrect). Specifically:

- **Page background:** `radial-gradient(circle at top left, #e5f0ff 0, #f3f4f6 40%, #e5e7eb 100%)` — a soft bluish-white wash.
- **Surface colors:** all semi-transparent whites — `rgba(255, 255, 255, 0.96)` to `rgba(248, 250, 252, 0.96)`.
- **Backdrop blur** is the defining technique, applied to:
  - The site header (`blur(20px)`)
  - Every nav pill (`blur(14px)`)
  - The hero card and hero visual (`blur(14-16px)`)
  - All cards (`.card`, `.quote-card`, `.service-card`, `.contact-form`, `.timeline-item`, `.faq` — all `blur(18px)`)
  - The CTA section inner panel (`blur(18px)`)
- **Five section banners** in the CSS explicitly use "GLASS" naming: `HEADER + NAV — LIGHT GLASS`, `HERO — LIGHT LIQUID GLASS`, `CARDS — LIGHT LIQUID GLASS`, `CTA — LIGHT LIQUID GLASS`, `IMAGE SYSTEM — LIGHT GLASS`.

**Color palette: royal blue on light**

| Token | Hex | Role |
|---|---|---|
| `--accent` | `#2563eb` | Primary blue accent |
| `--accent-strong` | `#1d4ed8` | Eyebrow / kicker text |
| `--accent-soft` | `#dbeafe` | Focus outlines, soft backgrounds |
| `--bg-page` | `#f3f4f6` | Page base |
| `--bg-surface` | `#ffffff` | Card surfaces |
| Heading color | `#020617` | Near-true-black for h1-h4 |

This is a **third distinct palette** in the project's history — neither the early-Dec sky→indigo gradient, nor the current Sky+Peach+Cream.

**The "glass meniscus" detail**

Every card has a `::before` pseudo-element with `background: linear-gradient(to bottom, rgba(255, 255, 255, 0.55), transparent 40%)` — creating a subtle white-to-transparent highlight along the top edge that mimics how light reflects off the top of a piece of glass. Combined with backdrop-blur and rounded corners, the result is unmistakably glass-like.

**Hover micro-animations everywhere**

Cards lift `translateY(-4px)`, nav pills `-1px`, buttons get `filter: brightness(1.03)`, images get `transform: translateY(-2px) scale(1.01)` plus `filter: saturate(1.06) contrast(1.05)`. The design rewarded mouse interaction with subtle physical response.

**Container width: 1120px** — wider than the early-Dec stand-in (980px) and noticeably wider than the current ezziclarity production. Liquid Glass took advantage of laptop/desktop viewports.

**Iterative polish documented in CSS comments**

The last ~80 lines of the stylesheet have explicit fix-comments:

```css
/* Home page: "What Working With Us Feels Like" image should NOT look cropped. */
/* Resources page: reduce the "squished" feel ... */
/* CONTACT PAGE POLISH (v3) */
```

Real iteration. The polish work was documented in code, not just in commit messages.

### Founder credentials elevated to the header

The Dec 28 header includes:

```html
<div class="brand-text">
  <span class="brand-name">Ezzi Clarity Educational Consulting</span>
  <span class="brand-tagline">Student Success and Experiential Learning Advisory</span>
  <span class="brand-founder">Founded by Arva Yusuf Ezzi, MEd (OISE, University of Toronto)</span>
</div>
```

The founder credit and credentials were displayed in the header on every page. The current static site doesn't carry this — it was removed somewhere between Dec 28 and the current state.

### The portrait WAS on the About page

`page-about.php` includes a `quote-card` block with `<img src=".../arva-portrait.png">`, "Meet the Founder" heading, and Arva's bio. ✅ ChatGPT was correct that there was a portrait. The removal happened later.

### Compliance disclaimer was already hardened

The Dec 28 footer carries the explicit *"All services are academic and career focused. No immigration or visa consulting is provided."* — and the Services page has a dedicated FAQ entry confirming this. By Dec 28, the regulatory boundary was already part of every page.

### Contact page was contact-info-rich

The Dec 28 contact page had:

- **Mobile:** +1 (647) 505-9487 (with `tel:` link)
- **Office:** +1 (226) 336-8100 (with `tel:` link)
- **Email:** info@ezziclarity.ca
- **Booking integration:** `https://book.titan.email/ezziclarity/intro` — Titan Email's booking flow
- **Google Maps embed** of the Waterloo office address
- **Photo:** advisor-student conversation image

The current static site doesn't surface phone numbers or the booking link. This is information that was **stripped during a later iteration or the static conversion** — worth noting because some of this content (phone, booking) is operationally important and may need to be reintroduced.

### Code patterns introduced in this era that survive today

- **`ec_get_page_url($slug)` helper** in `functions.php` — clever WordPress.com-safe slug-fallback for navigation stability when pages don't exist yet.
- **`ec_body_classes()` filter** — adds `page-resources` to the `<body>` of the Resources page. This is the origin of the `.page-resources` CSS hook still present in the current `style.css`.
- **Image assets** — `hero-ecosystem.png`, `services-{institution,student,employer}.png`, `arva-portrait.png`, `contact-advisor-student.png`, `section-feels-ezzi.png`, the 9 `resources-{academic,experiential,earlycareer}-{1,2,3}.png` set, and `logo-ec.svg` — all referenced in Dec 28 templates and all (except the two portrait files, now orphaned) still in `assets/images/` on the current site.
- **Component vocabulary** — `.section-cta`, `.section-cta-inner`, `.service-card`, `.service-illustration`, `.checklist`, `.faq`, `.eyebrow`, `.page-header`, `.hero-card`, `.quote-card`, `.process`/`process-step`/`process-number`, `.contact-list`, `.section-visual--feels` — every one of these class names is still in the current `style.css`. The design system's structural vocabulary was largely set by Dec 28.

---

## Jan–early-Apr 2026 (≈ but narrowly bracketed) — Liquid Glass v1.3.0 retired, theme renamed to `ezzi-clarity` and renumbered

≈ **Approximate but tightly bracketed by the Dec 28, 2025 archive on one side and the April 6, 2026 archive on the other.** No intermediate theme versions are preserved, but the diff between the two archives tells us exactly what changed in this period.

**The text-domain transition.** The Dec 28, 2025 `style.css` declared `Theme Name: Ezzi Clarity – Liquid Glass (Staging v4)`, text domain `ezzi-clarity-liquid-glass-staging-v4`, `Version: 1.3.0`. The April 6, 2026 `style.css` declares `Theme Name: Ezzi Clarity`, text domain `ezzi-clarity`, `Version: 3.0.0`. **The staging-era nomenclature is gone.** Whether the staging theme was renamed and renumbered, or whether a separate `ezzi-clarity` theme line replaced it, is not recoverable from the preserved sources — but by April 6 the production theme identity is plainly `ezzi-clarity`.

**Design changes that had already happened by April 6, 2026 (so they happened during this Jan–early-Apr window):**

- 🟢 **Typography swap to Plus Jakarta Sans.** The April 6 `style.css` opens with `@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@...&display=swap');` and uses it throughout — `--font-main: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;`. The Roboto + effective SF Pro of the Liquid Glass era is gone.
- 🟢 **Palette pivot to Sky + Peach + Cream.** The April 6 CSS defines `--sky: #5B8FA8`, `--peach: #E8835A`, `--cream: #F7F4EE`. The royal-blue `#2563eb` and bluish-white radial gradients of Liquid Glass are gone.
- 🟢 **The Liquid Glass aesthetic is essentially retired.** `backdrop-filter: blur(...)` survives **only** on the sticky `.site-header` (a 16px blur over a 97%-opaque cream background — basically just frosted-glass header polish). No card-level backdrop-blur, no glass meniscus `::before` highlights, no translucent radial gradients on surfaces.
- 🟢 **Trilingual expansion is complete.** EN, FR, AR all present as full page trees in the April 6 archive. French uses translated slugs (`a-propos`, `ressources`). Arabic uses `<html lang="ar" dir="rtl">` with a deliberately LTR header nav for visual stability.
- 🟢 **Founder portrait removed from the About page.** No reference to `arva-portrait.png` or `founder-arva.png` anywhere in April 6's `page-en-about.php`, `page-fr-about.php`, or `page-ar-about.php`. (Those PNGs remain in the current static site's `assets/images/` as orphans.)
- 🟢 **Founder credit relocated.** The header's persistent founder line from Dec 28 (`<span class="brand-founder">Founded by Arva Yusuf Ezzi…</span>`) is gone by April 6. Founder credentials now surface only in the About page and the footer's brand description block.
- 🟢 **Three-tier service framing locked in.** Students / Institutions / Employers across all three languages, with the same `.svc-pill` color-coding pattern still used today.

**Design changes that had NOT yet happened by April 6, 2026 (so they happened in the ~7 weeks AFTER April 6):**

- 🟢 **Tagline was still *"Less Noise. More Signal."*** at v3.0.0. The April 6 `page-en-index.php` has `<h1>Less Noise.<br>More Signal.</h1>` and `<meta property="og:title" content="Ezzi Clarity — Less Noise. More Signal.">`. The replacement to *"Clear paths. Confident decisions."* happened later than April 6.
- 🟢 **Phone numbers + Titan Email booking link still surfaced on Contact** at v3.0.0. Mobile `+1 (647) 505-9487`, Office `+1 (226) 336-8100`, prominent `https://book.titan.email/ezziclarity/intro` button. These were either streamlined or removed in the version-3-to-version-8 progression.
- ⚠ **Theme version progression 3.0.0 → 8.5.0** — at least five major version bumps in ~7 weeks. The contents of those bumps aren't preserved.

---

## April 6 to ~late-May 2026 (≈, narrow) — From v3.0.0 to v8.5.0, then static conversion

≈ **Approximate but narrow gap** — bracketed by the [April 6 v3.0.0 archive](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2026-04-06-wordpress-v3-0-0) and the current static site. About 7 weeks during which:

- The theme version bumped from **3.0.0 → 8.5.0** (five major versions over a short window — suggesting fast iteration, possibly tagged per deploy rather than per real release).
- The tagline was replaced: ***"Less Noise. More Signal." → "Clear paths. Confident decisions."***
- The Contact page was streamlined (phone numbers, Titan Email booking link no longer prominently surfaced on the current static site).

What didn't change in this window:

- The container width (`1140px` in both v3.0.0 and the current static site).
- The Plus Jakarta Sans typography.
- The Sky/Peach/Cream palette.
- The trilingual structure.
- The 9-card Resources page (Academic Transition / Experiential Learning / Early Career Development).
- The 4-step process and FAQ on the Services page.
- The Google Maps embed and disclaimer pattern on the Contact page.

So by late May 2026, the site's bones were stable; what changed in the last ~7 weeks was copy and contact-page polish, not architecture or design system. That's also when the WordPress-to-static conversion happened.

---

## Q2 2026 — WordPress-to-static migration

The WordPress build eventually felt operationally heavy for what was essentially a design-system-plus-content marketing site. The conversion stripped:

- PHP templates
- WordPress runtime
- Plugin dependencies
- wp-admin
- Database coupling

It preserved:

- Design system (post-Liquid-Glass version)
- Typography (post-pivot Plus Jakarta Sans)
- CSS class vocabulary
- Trilingual structure
- Card components
- Imagery
- Content

The result became plain static HTML — one file per page per language, one shared `style.css` (~1650 lines including the now-removed theme metadata header), a small inline JS snippet per page for mobile-nav drawer behavior, and a static multilingual routing scheme with a language gateway at `/`. **This is the architecture of the current repo.**

The post-WordPress site **replaced** both the Dec 2025 stand-in AND the WordPress build (rather than evolving directly from either). The Dec 2025 source files were retired; the WordPress theme was decommissioned. Both eras would have been lost if Vijay hadn't preserved them — which he did, and they're now archived in `docs/archive/`.

✅ Current architecture verifiable. ≈ Migration timeline approximate.

---

## 2026-05-27 to 2026-05-28 — Claude Code era

Documented in full at [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md). Brief recap:

- **`www.ezziclarity.ca`** added as a second Custom Domain on Cloudflare Pages.
- **WordPress remnants scrubbed**: `style.css` theme metadata header, `class="static-site"` on 14 HTML pages, orphan `.page-{en,fr,ar}-services` CSS selectors, the `README_STATIC.txt` conversion note.
- **Project documentation surface added**: `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `ROADMAP.md`, the `docs/superpowers/` scaffold, `.gitignore`, GitHub About panel filled in.
- **GitHub Wiki built out** (this is what you're reading) with originally nine pages.
- **`v1.0.0` release tagged** — "Trilingual marketing site live", marking the current state as the first formal milestone.
- **Project History page revised four times** — first after the Dec early-2025 stand-in source surfaced, second after the Dec 28, 2025 WordPress theme PHP files surfaced, third after the full Liquid Glass theme CSS surfaced, and fourth after the **April 6, 2026 WordPress `Ezzi Clarity v3.0.0` theme** surfaced (which closed most of the previously-≈approximate Jan–Apr 2026 gap).
- **All three pre-Claude eras archived** under `docs/archive/` in the repo with READMEs explaining what each is and how it differs from the current site:
  - [`2025-12-static-standin/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin) — early-Dec 2025, English-only B2C family-services stand-in
  - [`2025-12-28-wordpress-liquid-glass-staging-v4/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4) — late-Dec 2025, B2B+B2C pivot complete, Liquid Glass v1.3.0
  - [`2026-04-06-wordpress-v3-0-0/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2026-04-06-wordpress-v3-0-0) — April 2026, post-Liquid-Glass `ezzi-clarity` v3.0.0, trilingual EN/FR/AR, Plus Jakarta Sans

---

## June 2026 — Two-pillar restructure and the Soft Modern redesign

✅ Both changes are verified in git history.

### 2026-06-08 — Two-pillar restructure (Consulting + Books, student-only focus)

Branch `restructure/two-pillar-consulting-books`. The site grew from a single consulting pillar into two pillars under the same brand — no rebrand — unified by a "transition and belonging" theme.

- **Services → Consulting rename.** `/en/services/ → /en/consulting/`, `/fr/services/ → /fr/conseil/`, `/ar/services/ → /ar/consulting/`, with 301 redirects in `_redirects`, updated `sitemap.xml`, canonicals, and every cross-language `lang-switch` link. French gained the new slug `conseil`; Books gained `livres`.
- **B2B dropped entirely.** The Institutions and Employers service tiers were removed. Consulting is now **student-only**: academic and career transition coaching, communication workshops, study strategies. The home, Resources, and Contact pages were reframed to a student focus; the footer brand copy and meta descriptions were rewritten to drop the student–institution–employer trio.
- **New Books pillar** (`/en/books/`, `/fr/livres/`, `/ar/books/`). A passion-first page led by the children's-book series — picture books and early readers about kids from immigrant families settling into a new country, drawn from Arva's 10+ years teaching that age group — plus an Educational Guides section (plain-language student guides). Honest "in development / coming soon" states; no placeholder covers.
- **Home reframed** into "two chapters": *We advise* (student consulting) and *We write* (books), under the transition-and-belonging theme.
- **About** updated to note Arva as a long-time educator and author, with a link to Books.
- **Six pages per language** — home, about, consulting, books, resources, contact.
- **Arabic** strings on the restructured pages await native-speaker review before active promotion (`docs/superpowers/specs/arabic-review-checklist.md`).

### 2026-06-11 — Soft Modern redesign (visual refresh + layout rework)

Branch `redesign/soft-modern`, PR #3, 19 commits. The visual direction was chosen through a structured visual-companion brainstorm — **Soft Modern** beat out Editorial Warmth and Crafted mockups; Fraunces italic serif accents were added as a signature detail on Latin pages (EN/FR). Copy, pages, and URLs are completely unchanged; this is a pure design-layer change applied across all 18 language pages, the gateway, and the 404.

Key changes:
- **Fonts.** Three families via valid top-of-file `@import`: Plus Jakarta Sans (workhorse), Fraunces (italic serif accents on EN/FR H1s and chapter labels), IBM Plex Sans Arabic (Arabic headings and buttons — previously missing, causing fallback to the Latin font).
- **Design system additions.** 16px base size; glass surface tokens (`--glass`, `--glass-border`, `--shadow-glass-*`); gradient page wash (`--wash`); new radius steps.
- **Floating frosted pill header.** Sticky header became a floating frosted pill with `backdrop-filter: blur(…)` and a `@supports` fallback.
- **Glass cards, CTA panel, floating chip trust bar, hero blob, chip eyebrows, palette-tint overlays on imagery.**
- **Home chapter pair (`.chapter-pair` / `.chapter-card`)** — "We advise / We write" as a side-by-side pair at wider viewports.
- **About columns with founder placeholder frame** — gradient placeholder (`.founder-frame`); `arva-portrait.png` can be dropped in as an opt-in later.
- **Consulting process redesigned** as a stepped vertical timeline.
- **Scroll reveals** via IntersectionObserver, fully gated behind `prefers-reduced-motion`.
- **RTL / Arabic improvements** including IBM Plex Sans Arabic on headings/buttons and `letter-spacing: 0` on Arabic text.
- Subagent-driven execution with two-stage reviews; 20-page automated verification sweep (HTTP 200 on all pages, structural greps, CSS brace balance) — all green.

### A historically significant discovery

🟢 The static site had been carrying a `/* V8.5 REVAMP OVERRIDES */` CSS layer containing a navy/teal/coral palette — and, critically, a **mid-file `@import`** for Sora font. Browsers silently ignore `@import` declarations that appear after any non-`@import` CSS rule, which means **Sora never loaded**. More significantly, this override layer's palette tokens (navy/teal/coral) **overrode the Sky/Peach/Cream tokens** defined earlier in the same file.

The implication: the live site from the static conversion until 2026-06-11 never actually displayed the documented Sky/Peach/Cream design. The v8.5 era's real on-screen appearance was the **navy/teal/coral override palette**. The Sky/Peach/Cream tokens were present in the CSS but overridden in cascade order. This corrects the earlier assumption (carried in the April-6-to-static section above) that the static conversion preserved the v8.5 Sky/Peach/Cream appearance.

The override block was removed in commit `cad51e7` on the redesign branch; it is preserved in git history.

---

## Rejected directions and out-of-scope items

### "Liquid Glass" visual treatment

🟢 The most fully developed design direction that was eventually retired. Real production-staging theme (text domain `ezzi-clarity-liquid-glass-staging-v4`, version `1.3.0`). Light-mode glass-morphism with backdrop-blur, semi-transparent radial gradients, royal-blue accents, and Apple system fonts. Visually striking but ultimately judged too tech-centric / cold for the practice's intended emotional register. Full stylesheet preserved in the [Dec 28 archive](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4).

### Blog system

Considered multiple times across both eras. Deferred because:

- Content cadence was uncertain.
- Risk of the section looking abandoned.
- The practice's voice was more advisory than editorial.

### Client portal / scheduling integration

The Dec 28, 2025 era AND the April 6, 2026 v3.0.0 era both surfaced a Titan Email-based booking link (`https://book.titan.email/ezziclarity/intro`) prominently on the Contact page. The current static site retains the link in the footer but doesn't foreground it. The streamlining of phone numbers and booking link happened in the **v3.0.0 → v8.5.0** window (April 6 → ~late May 2026), not earlier. Whether the booking integration is still being used operationally isn't recorded here.

### Carrying dark mode forward

The Dec 2025 stand-in had full dark mode support via `prefers-color-scheme`. The post-WordPress site doesn't. Whether this was intentional or just lost in conversion isn't recorded.

---

## Final stack (June 2026)

| Layer | Platform |
|---|---|
| Editing | VS Code, plus Claude Code sessions from WSL |
| Version control | Git |
| Repository | GitHub (`vijaybpanangi/ezziclarity`) |
| Hosting | Cloudflare Pages |
| DNS | Cloudflare |
| Domain registrar | Cloudflare Registrar |
| Custom domains | `ezziclarity.ca` (apex), `www.ezziclarity.ca` |

The deployment workflow is **`local edits → git commit → GitHub push → Cloudflare auto-deploy`**, with no manual upload or admin-panel step.

---

## Sources and methodology

- **🟢 Primary source (early-Dec 2025 stand-in):** Vijay preserved the actual production source files from the December 2025 site and provided them on 2026-05-28. Archived under [`docs/archive/2025-12-static-standin/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin) in the main repo.
- **🟢 Primary source (Dec 28, 2025 WordPress "Liquid Glass" theme):** Vijay also preserved and provided (2026-05-28) the PHP template files AND the full theme stylesheet (~870 lines of CSS) for the WordPress.com-hosted theme as of Dec 28, 2025. Archived under [`docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4). The CSS confirmed the theme's actual `Version: 1.3.0`, the light-mode (not dark) glass design language, the effective Apple system font typography (Roboto loaded but overridden by SF Pro in the cascade), and the distinct text-domain `ezzi-clarity-liquid-glass-staging-v4`.
- **🟢 Primary source (April 6, 2026 WordPress `Ezzi Clarity v3.0.0` theme):** Vijay provided (2026-05-28) the full theme — 25 PHP templates + 1 ~870-line stylesheet — that was live on `ezziclarity.ca` after the Liquid Glass staging era was retired. Archived under [`docs/archive/2026-04-06-wordpress-v3-0-0/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2026-04-06-wordpress-v3-0-0). This artifact closed most of the previously-≈approximate Jan–Apr 2026 gap by confirming what had already happened by April 6 (typography swap, palette pivot, trilingual expansion, Liquid Glass aesthetic retired, founder portrait removed) and what was still pending (tagline still "Less Noise. More Signal.", phone numbers + Titan booking link still surfaced). Encoding caveat: the Arabic strings in the AR page templates arrived as mojibake and were reconstructed from the EN/FR parallels — the structural template logic is verbatim.
- **≈ ChatGPT collaboration log:** Vijay provided (2026-05-28) a long-form chronological reconstruction from ChatGPT. ChatGPT explicitly flagged most of its narrative as approximate; subsequent primary-source verification confirmed some claims and corrected others. Specific corrections this revision documented:
  - The B2C→B2B audience pivot happened in **~3 weeks** (between early-Dec and Dec 28), not as a long evolution.
  - **Inter, Roboto, and effectively Apple system fonts (SF Pro)** all shipped in production at different points before Plus Jakarta Sans landed. ChatGPT had listed Inter and Roboto as "rejected"; reality is more nuanced.
  - **"Liquid Glass" was a real staging theme** at version 1.3.0 (text domain `ezzi-clarity-liquid-glass-staging-v4`) by Dec 28, with a full sophisticated CSS design system (backdrop-blur, glass meniscus highlights, hover micro-animations, light-mode royal-blue palette). Not just an experimental sketch.
  - Arva's languages are **English, Arabic, Hindi, Urdu, Gujarati** — five fluent languages. ChatGPT's claim of "intermediate French" was confabulation; Urdu was missed.
  - **Arva's full name is Arva Yusuf Ezzi**; the middle name was previously absent from history.
  - **Phone numbers** (mobile +1 647 505-9487, office +1 226 336-8100) and a **Titan Email booking link** were visible in Dec 28 production AND still in v3.0.0 (April 6, 2026), but are not surfaced on the current site. So they survived longer than first thought — the streamlining happened in the v3.0.0 → v8.5.0 window (April 6 to ~late May 2026), not earlier.
- **✅ Codebase verification:** the current `style.css`, HTML files, DNS records, and git history were inspected to confirm or refute specific claims.

If you have additional context that should be preserved here — old screenshots of any era, intermediate theme stylesheets between **v3.0.0 (April 6, 2026)** and **v8.5.0** (the static-conversion source), brand-brief documents, anything that fills in the remaining narrow approximate section — drop them into a Pull Request against the Wiki, or open an issue on the main repo.
