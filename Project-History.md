# Project History

The site you see today is the product of roughly six months of evolution across multiple eras and two AI collaborators. This page is the integrated history.

> **Update note (2026-05-28, revised twice).** This page was first rewritten after Vijay provided the early-December 2025 stand-in source code (which contradicted several claims from a ChatGPT collaboration log). It was then revised a second time when Vijay also provided the **late-December 2025 WordPress theme** files (the "Liquid Glass staging v4" iteration) — which filled in the missing middle of the timeline and corrected several more details, including the founder's full name, language list, and the speed of the B2C→B2B audience pivot.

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

By **December 28, 2025** — only ~3 weeks after the stand-in's launch — a custom WordPress theme called **Ezzi Clarity Liquid Glass** was already at staging **v4** (`functions.php` enqueues the stylesheet as `ezzi-clarity-liquid-glass-staging-v4-style`).

This era reveals a **major pivot** that happened astonishingly fast:

### The B2C → B2B pivot is complete

The audience framing in this WordPress iteration is the same as the **current site** (not the same as the stand-in 3 weeks earlier):

- **Students** — domestic and international, navigating Canadian academic systems
- **Institutions** — universities and colleges
- **Employers** — engaging early-career talent

Three service tiers — **Institutional Services**, **Student Services**, **Employer Services** — each with dedicated cards, illustrations, and bullet lists. This is the positioning the site has carried ever since.

### "Less Noise. More Signal." was still the tagline

The Dec 28 homepage H1 is still `<h1>Less Noise. More Signal.</h1>`. The tagline-replacement to "Clear paths. Confident decisions." happened later than this WordPress era. ChatGPT's claim that the earlier tagline existed was correct; the timing of its replacement was further along the timeline than the log suggested.

### Typography was Roboto, not Plus Jakarta Sans

The Dec 28 `header.php` enqueues Roboto:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,500;0,700;1,400&display=swap" rel="stylesheet">
```

ChatGPT had listed Roboto as one of the typefaces "rejected before settling on Plus Jakarta Sans". Reality is **Roboto shipped in production** in this WordPress era, then was later replaced. Same correction we made for Inter on the earlier stand-in.

### "Liquid Glass" was real, not just a sketch

The theme handle `ezzi-clarity-liquid-glass-staging-v4-style` confirms that the "Liquid Glass" design direction ChatGPT described (translucency effects, dark accents, backdrop-blur usage) was an actual production-staging deployment, not just an exploration. It went through at least 4 staging iterations.

The theme stylesheet itself isn't in the archive (only the PHP templates), but the markup expects a `.section-visual--feels` modifier, generous use of `card`/`card-with-tag` patterns, hero panels with image visuals, and the `.page-resources` body-class hook — all consistent with a sophisticated design system.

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

## Q1–Q2 2026 (≈) — Further WordPress iteration, from "Liquid Glass v4" to `Version: 8.5.0`

≈ **Approximate.** The Dec 28 staging-v4 theme continued to iterate over the next several months, eventually reaching the `Version: 8.5.0` recorded in the legacy theme metadata that survived (until cleanup) in the current `style.css`. The transitions during this stretch — based on diffs between Dec 28 and the current state — must have included:

- **Typography swap** from Roboto → Plus Jakarta Sans.
- **Palette pivot** from the "Liquid Glass" direction to the warmer Sky / Peach / Cream tokens. The dark-mode-friendly translucency effects were retired in favor of a single warm-light palette.
- **Tagline replacement** from *"Less Noise. More Signal."* → *"Clear paths. Confident decisions."*
- **Trilingual expansion** — French and Arabic added, with French translated URL slugs (`/fr/a-propos/`, `/fr/ressources/`) and Arabic with RTL handling (`<html dir="rtl">` + `dir="ltr"` override on the language switcher).
- **Founder credit relocated** from the persistent header into the About page.
- **About page portrait removed** — the `arva-portrait.png` reference (and a duplicate `founder-arva.png`) became orphan assets in `assets/images/`.
- **Phone numbers and booking link removed** from the visible Contact page (no longer surfaced on the current static site).
- **Theme version progression** from `staging-v4` to final `Version: 8.5.0` — implying many subsequent iterations.

Why this much change? The "Liquid Glass" direction was visually striking but, per the ChatGPT collaboration log, was eventually judged "too tech-centric, too visually heavy, reduced warmth and trust, weakened readability." The pivot to the current Sky/Peach/Cream palette and Plus Jakarta Sans typography is part of a deliberate move toward "warmer, more grounded, more advisor-like" — and the trilingual expansion reflects an expansion of who the site can reach.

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

🟢 The most fully developed design direction that was eventually retired. Real production-staging theme (`ezzi-clarity-liquid-glass-staging-v4-style`). Translucency, backdrop-blur, dark accents. Visually striking but ultimately judged too tech-centric / cold for the practice's intended emotional register.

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
- **🟢 Primary source (Dec 28, 2025 WordPress "Liquid Glass" theme):** Vijay also preserved and provided (2026-05-28) the PHP template files for the WordPress.com-hosted theme as of Dec 28, 2025. Archived under [`docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-28-wordpress-liquid-glass-staging-v4).
- **≈ ChatGPT collaboration log:** Vijay provided (2026-05-28) a long-form chronological reconstruction from ChatGPT. ChatGPT explicitly flagged most of its narrative as approximate; subsequent primary-source verification confirmed some claims and corrected others. Specific corrections this revision documented:
  - The B2C→B2B audience pivot happened in **~3 weeks** (between early-Dec and Dec 28), not as a long evolution.
  - **Roboto and Inter both shipped in production** (not just rejected) before Plus Jakarta Sans landed.
  - **"Liquid Glass" was a real staging theme** at v4 by Dec 28, not just an experimental sketch.
  - Arva's languages are **English, Arabic, Hindi, Urdu, Gujarati** — five fluent languages. ChatGPT's claim of "intermediate French" was confabulation; Urdu was missed.
  - **Arva's full name is Arva Yusuf Ezzi**; the middle name was previously absent from history.
  - **Phone numbers** (mobile +1 647 505-9487, office +1 226 336-8100) and a **Titan Email booking link** were visible in Dec 28 production but are not surfaced on the current site.
- **✅ Codebase verification:** the current `style.css`, HTML files, DNS records, and git history were inspected to confirm or refute specific claims.

If you have additional context that should be preserved here — old screenshots, intermediate theme stylesheets (especially the `style.css` for the Liquid Glass staging theme, which would be a major historical artifact), brand-brief documents, anything that fills in the approximate sections — drop them into a Pull Request against the Wiki, or open an issue on the main repo.
