# Project History

The site you see today is the product of roughly six months of evolution across multiple eras and two AI collaborators. This page is the integrated history.

> **Update note (2026-05-28, revised thrice).** This page was rewritten three times on the same day as Vijay surfaced progressively more primary-source material — first the early-December 2025 stand-in code, then the Dec 28, 2025 WordPress theme PHP templates, and finally the Liquid Glass theme's CSS itself (which clarified that the design was **light-mode**, used **Apple system fonts (SF Pro)** effectively, and was at internal theme version **`1.3.0`** — with the theme's *text domain* `ezzi-clarity-liquid-glass-staging-v4` distinct from the `ezzi-clarity` text domain whose final `Version: 8.5.0` showed up in the legacy static stylesheet). Each pass corrected claims from the prior reconstruction.

## Sources and certainty

Statements on this page are tagged so a reader can tell which is which:

- 🟢 **Primary source** — confirmed against source code preserved in this repo: the [early-Dec 2025 stand-in](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin) or the [Dec 28, 2025 WordPress "Liquid Glass" staging v4 theme](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4).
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

## Q1–Q2 2026 (≈) — From "Liquid Glass v1.3.0" to the `ezzi-clarity` v8.5.0 line

≈ **Approximate.** Between Dec 28, 2025 and the static conversion in Q2 2026, the project went through substantial change. Some of it can be inferred from the diffs between Dec 28 and the current state; the rest is reconstructed from the ChatGPT collaboration log.

**The text-domain transition.** The Dec 28 `style.css` has text domain `ezzi-clarity-liquid-glass-staging-v4` at version `1.3.0`. The eventual static site's `style.css` (until the May 2026 cleanup) carried `Theme Name: Ezzi Clarity`, text domain `ezzi-clarity`, `Version: 8.5.0`. These are **two distinct text-domain identities**. Possibilities:

1. The Liquid Glass staging theme was retired entirely; an older `ezzi-clarity` theme line continued in parallel and reached v8.5.0 — eventually that's what got statically converted.
2. The Liquid Glass theme was renamed and re-versioned to take over the `ezzi-clarity` text-domain identity, with version numbers reset / restarted to track a different scheme.
3. Multiple staging themes (`staging-v5`, `staging-v6`, etc.) existed and were tried, with the final production landing on a non-staging `ezzi-clarity` theme that synthesized lessons from the staging experiments.

The codebase doesn't preserve enough evidence to choose between these.

**Visible changes between Dec 28 and the static conversion:**

- **Typography swap** from SF Pro / Roboto → Plus Jakarta Sans. The Apple-system-fonts effective typography of the Liquid Glass theme gave way to Plus Jakarta Sans across all viewports.
- **Palette pivot** from the Liquid Glass blue-on-light (`#2563eb` accent on bluish whites, with backdrop-blur) → the warmer Sky + Peach + Cream tokens (no backdrop-blur, no glass meniscus, no translucent radial gradients). A fundamentally different design language.
- **Tagline replacement** from *"Less Noise. More Signal."* → *"Clear paths. Confident decisions."*
- **Trilingual expansion** — French (translated URL slugs `/fr/a-propos/`, `/fr/ressources/`) and Arabic (RTL layout with LTR override on the language switcher) added.
- **Founder credit relocated** from the persistent header into the About page only.
- **About page portrait removed** — the `arva-portrait.png` reference removed; the file (and a duplicate `founder-arva.png`) became orphan assets in `assets/images/`.
- **Phone numbers and booking link removed** from the visible Contact page (mobile +1 647 505-9487, office +1 226 336-8100, and the Titan Email booking link — all gone from the current static site).
- **Container width reduction** — from 1120px (Liquid Glass) to a narrower current value.

**Why this much change?** The "Liquid Glass" design language was technically impressive but, per the ChatGPT collaboration log, was eventually judged *"too tech-centric, too visually heavy"*. The CSS comments themselves call out late polish work fixing perception issues (cards looking cropped, illustrations feeling squished). The eventual pivot to the warmer Sky/Peach/Cream palette and Plus Jakarta Sans typography aligns with a deliberate move from "futuristic glass" toward "warm, grounded, advisor-like." And the trilingual expansion reflects an expansion of who the site is meant to reach.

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
- **Project History page revised twice** — first after the Dec early-2025 stand-in source surfaced, then a second time after the Dec 28, 2025 WordPress theme files surfaced.
- **Both pre-claude eras archived** under `docs/archive/` in the repo with READMEs explaining what each is and how it differs from the current site.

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

The Dec 28 era had a Titan Email-based booking link (`https://book.titan.email/ezziclarity/intro`), but the current static site doesn't surface it. Whether scheduling has moved to a different tool, or just isn't being foregrounded, isn't recorded.

### Carrying dark mode forward

The Dec 2025 stand-in had full dark mode support via `prefers-color-scheme`. The post-WordPress site doesn't. Whether this was intentional or just lost in conversion isn't recorded.

---

## Final stack (May 2026)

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
- **≈ ChatGPT collaboration log:** Vijay provided (2026-05-28) a long-form chronological reconstruction from ChatGPT. ChatGPT explicitly flagged most of its narrative as approximate; subsequent primary-source verification confirmed some claims and corrected others. Specific corrections this revision documented:
  - The B2C→B2B audience pivot happened in **~3 weeks** (between early-Dec and Dec 28), not as a long evolution.
  - **Inter, Roboto, and effectively Apple system fonts (SF Pro)** all shipped in production at different points before Plus Jakarta Sans landed. ChatGPT had listed Inter and Roboto as "rejected"; reality is more nuanced.
  - **"Liquid Glass" was a real staging theme** at version 1.3.0 (text domain `ezzi-clarity-liquid-glass-staging-v4`) by Dec 28, with a full sophisticated CSS design system (backdrop-blur, glass meniscus highlights, hover micro-animations, light-mode royal-blue palette). Not just an experimental sketch.
  - Arva's languages are **English, Arabic, Hindi, Urdu, Gujarati** — five fluent languages. ChatGPT's claim of "intermediate French" was confabulation; Urdu was missed.
  - **Arva's full name is Arva Yusuf Ezzi**; the middle name was previously absent from history.
  - **Phone numbers** (mobile +1 647 505-9487, office +1 226 336-8100) and a **Titan Email booking link** were visible in Dec 28 production but are not surfaced on the current site.
- **✅ Codebase verification:** the current `style.css`, HTML files, DNS records, and git history were inspected to confirm or refute specific claims.

If you have additional context that should be preserved here — old screenshots of the Liquid Glass theme in production, intermediate theme stylesheets between v1.3.0 (Dec 28) and the final v8.5.0, brand-brief documents, anything that fills in the approximate sections — drop them into a Pull Request against the Wiki, or open an issue on the main repo.
