# Project History

The site you see today is the product of roughly six months of evolution across multiple eras and two AI collaborators. This page is the integrated history.

> **Update note (2026-05-28).** This page was substantially revised after Vijay provided the actual source code of the December 2025 production site. Several earlier claims (reconstructed from a ChatGPT collaboration log) turned out to be wrong about the original framing — they described the *current* state, not the *original*. The corrected timeline below treats the December 2025 source as primary evidence and downgrades the inferred narrative accordingly.

## Sources and certainty

Statements on this page are tagged so a reader can tell which is which:

- 🟢 **Primary source** — confirmed against the December 2025 source code (preserved in [`docs/archive/2025-12-static-standin/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin)) or against the current codebase.
- ✅ **Verified** — confirmed against the live site, current DNS, current git history.
- ≈ **Approximate** — reconstructed from a ChatGPT collaboration log (provided 2026-05-28). Plausible but not independently verifiable.
- ⚠ **Inferred** — best-guess context filling gaps. Treat as background, not as canonical record.

---

## Q4 2025 — Project origin and incorporation

🟢 **Primary source.** The December 2025 stand-in carries explicit legal details that anchor this era:

- **Full legal name:** Ezzi Clarity Educational Consulting Services Inc.
- **Jurisdiction:** Incorporated under the laws of British Columbia, extra-provincially registered in Ontario.
- **Ontario Corporation Number:** 1001423284.
- **Head Office (BC):** 650 West Georgia Street, Suite 2110, Vancouver, BC V6B 4N8.
- **Principal Place of Business (ON):** 180 Northfield Drive West, Unit 4, 1st Floor, Waterloo, ON N2L 0C7.
- **Domain:** `ezziclarity.ca` registered through Cloudflare Registrar (Vijay's account).
- **Email:** `info@ezziclarity.ca`.

The original brief, judging from the Dec 2025 site's voice, was deliberately family-services-flavored: a small, hands-on education advisory for **students and families** navigating Canadian post-secondary decisions. Not the institutional consulting practice the site would later become.

### Original audiences (Dec 2025) — B2C framing

The original About page named three audiences:

- **Students** — choosing programs, managing applications, changing direction.
- **Parents & Families** — supporting a student, balancing budgets, making informed decisions.
- **Adult Learners** — upgrading skills, changing fields, returning to formal education.

🟢 **Primary source** — verifiable in the archived `docs/archive/2025-12-static-standin/about.html` and contact form's "I am a" dropdown.

This is **not** the "Students / Institutions / Employers" triangle the current site uses. That triangle is a later pivot, not the original framing — a correction worth noting because the ChatGPT collaboration log had described the triangle as foundational, which turned out to be false.

### The compliance instinct (Dec 2025)

The original site already showed awareness of regulatory boundaries — though it framed them differently from the current explicit "no immigration or visa advice" disclaimer. The Dec 2025 Resources FAQ said:

> *"We do not guarantee admissions or specific outcomes. We focus on improving decision quality, reducing avoidable mistakes, and helping you move with a clear plan."*

The harder regulatory boundary (the explicit immigration / visa disclaimer that appears on every current page) was strengthened during the later WordPress build — likely after legal review, or as the practice's positioning pivoted toward institutional work where the immigration adjacency mattered more.

---

## December 2025 — The static stand-in goes live

🟢 **Primary source.** All source files preserved in `docs/archive/2025-12-static-standin/`.

The first production version of `ezziclarity.ca` was a **single-language English-only static site**, explicitly framed as transitional. Every page carried a yellow banner reading:

> *"This is a temporary stand in site while our full Ezzi Clarity website is being built. A more complete version will be launching here soon."*

### Original brand and voice

- **Tagline (and page title on every page):** *"Less Noise. More Signal."*
- **Homepage H1:** *"Less noise. More signal in your education decisions."*
- **Voice:** B2C, family-oriented, slightly skeptical. *"Cut through vague advice, crowded options, and guesswork. No drama, no gimmicks, just clear plans you can actually follow."*
- **Trust signals:** "Realistic. Calm. Specific." badge on the hero card. "Direct, but kind." in the third pillar.

### Original design system

| Element | Dec 2025 value |
|---|---|
| **Body / UI font** | Inter |
| **Heading font** | Playfair Display (serif) |
| **Primary color** | Sky blue `#0ea5e9` |
| **Accent gradient** | Sky blue → Indigo `#0ea5e9 → #6366f1` |
| **Background** | Light grey `#f9fafb`, with alt sections at `#f3f4f6` |
| **Text** | Slate `#111827` for headings, `#4b5563` for body |
| **Theme color (PWA)** | `#0ea5e9` |
| **Stylesheet** | Single `styles.css`, ~600 lines, organized by section comment |
| **Dark mode** | Yes — full `@media (prefers-color-scheme: dark)` block |
| **Container max-width** | 980px |
| **Logo** | EC monogram in circular sky→indigo gradient SVG (`favicon.svg` doubled as the header logo) |

The Inter + Playfair Display pairing is a classic editorial choice — neutral readable sans for body, classical serif for headings. The sky→indigo gradient was the brand's defining visual flourish, used on buttons, the logo, and the CTA section background.

### Original page structure

Five flat HTML files at the root, plus auxiliary assets:

```
/index.html        ← Homepage (hero, three pillars, four-step process, testimonials, CTA)
/about.html        ← Story, approach, three values, who-we-serve
/services.html     ← Four services + timeline
/resources.html    ← FAQs + planning prompts
/contact.html      ← Form + addresses + meeting prep
/styles.css        ← Single stylesheet
/favicon.svg       ← EC monogram
/logo-ec.svg       ← Identical SVG to favicon
/robots.txt        ← Allow all, points to sitemap
/site.webmanifest  ← PWA manifest (not in archive — reconstructible)
/sitemap.xml       ← Not in archive — would have listed 5 pages
```

### Original service offerings (Dec 2025)

Four service tiers:

1. **Clarity Session** — focused single session with written summary.
2. **Pathway Planning Package** — deeper engagement, option mapping, 6–12 month roadmap.
3. **Application & Documentation Support** — application strategy, deadline tracking, document review.
4. **Workshops & Group Sessions** — for schools, organizations, community groups.

🟢 **Primary source** — verifiable in `docs/archive/2025-12-static-standin/services.html`.

These services were **client-facing, family-services-shaped**. They look quite different from what the current site implies about the practice's focus.

### Original positioning vs. current

| Dimension | Dec 2025 stand-in | Current production |
|---|---|---|
| **Tagline** | "Less Noise. More Signal." | "Clear paths. Confident decisions." |
| **Audiences** | Students · Parents & Families · Adult Learners | Students · Institutions · Employers |
| **Languages** | English only | EN / FR / AR |
| **Typography** | Inter + Playfair Display | Plus Jakarta Sans |
| **Palette** | Sky → Indigo gradient | Sky Blue + Warm Peach + Cream |
| **Dark mode** | Yes | No |
| **Tone** | B2C, family-oriented | B2B-leaning, institutional |
| **Disclaimer** | Soft ("we don't guarantee outcomes") | Hard ("No immigration or visa advice") |

🟢 All Dec 2025 columns are primary-source-verified. ✅ All current columns are codebase-verified.

---

## Q1–Q2 2026 (≈) — The WordPress theme build

A separate, more substantial build was happening in parallel to the Dec 2025 stand-in — the "more complete version" the banner promised. This was built as a **custom WordPress theme** named `Ezzi Clarity`, text domain `ezzi-clarity`.

The theme version eventually reached **`Version: 8.5.0`** before the static conversion. The high minor-version count implies a long iteration arc — likely 6–8 months of refinement.

### Major changes that happened during the WordPress era

The differences between Dec 2025 and the current site (the table above) are the things that changed during this WordPress build:

**1. The audience pivot — from B2C to B2B+B2C.** The "Students / Parents & Families / Adult Learners" framing gave way to the "Students / Institutions / Employers" triangle. The practice's positioning shifted from family-services to institutional-consulting. This is the single most important narrative change: the brand reframed who it was for.

**2. The typography swap — Inter+Playfair → Plus Jakarta Sans.** The Dec 2025 editorial serif+sans pairing was replaced with a single humanist sans across everything. Cleaner, more modern, less "magazine," more "system."

**3. The palette evolution — Sky+Indigo gradient → Sky+Peach+Cream tokens.** The vibrant blue-purple gradient gave way to a warmer, more grounded palette. Indigo disappeared entirely. Cream replaced cool grey as the secondary surface color. Warm peach became the accent.

**4. The tagline swap — "Less Noise. More Signal." → "Clear paths. Confident decisions."** The earlier framing was reactive ("noise is bad, we filter it"). The replacement was outcome-focused ("clarity and confidence are good, we provide them"). Same emotional intent, more inviting register.

**5. Trilingual expansion — added French and Arabic.** With French translated URL slugs (`/fr/a-propos/`, `/fr/ressources/`), Arabic with RTL layout (`<html dir="rtl">`), and a deliberate LTR override on the language switcher to keep EN/FR/AR pill order recognizable regardless of page direction.

**6. The disclaimer hardened.** From soft "we don't guarantee outcomes" to explicit "Academic and career focused only. No immigration or visa advice provided." appearing on every page, plus a dedicated FAQ entry.

**7. The About page lost its portrait.** A portrait of the founder Arva had been displayed at some point during the WordPress era. It was removed before the static conversion. Two byte-identical orphan PNGs (`arva-portrait.png`, `founder-arva.png`, ~1.93 MB each, same MD5) survive in `assets/images/` as the only remnant.

**8. Imagery overhauled.** The Dec 2025 stand-in had no imagery beyond the logo. The WordPress build introduced photographic and illustrative hero/section imagery — eventually converging on a soft photorealism / pencil-sketch hybrid style depicting educational ecosystems.

**9. Components extended.** The basic card vocabulary from Dec 2025 (`.card`, `.card-with-tag`, `.btn-primary`, `.btn-secondary`) gained a richer set: `.eyebrow`, `.service-card`, `.svc-pill`, `.page-resources` body-class hook, hero-card patterns, trust-bar patterns, more nuanced section variants.

**10. Dark mode disappeared.** The Dec 2025 stand-in had full dark-mode support via `prefers-color-scheme`. The current site doesn't. Either intentionally dropped or just not carried forward through the conversion — undetermined.

≈ All ten items are codebase-verifiable (current state) but only inferable (not directly traceable) for which order and reasoning they evolved in during the WordPress era.

---

## Q2 2026 (≈) — WordPress-to-static migration

At some point the WordPress build felt operationally heavy for what was essentially a design-system-plus-content marketing site. The conversion stripped:

- PHP templates
- WordPress runtime
- Plugin dependencies
- wp-admin
- Database coupling

It preserved:

- Design system (the post-WordPress version of it)
- Typography choices (Plus Jakarta Sans)
- CSS class vocabulary
- Trilingual structure
- Card components
- Imagery
- Content

The result became plain static HTML — one file per page per language, one shared `styles.css` (originally `style.css`, ~1650 lines), a small inline JS snippet for mobile-nav drawer behavior per page, and a static multilingual routing scheme with a language gateway at `/`. This is the architecture you see in the current repo.

The post-WordPress site **replaced** the Dec 2025 stand-in (rather than evolving from it). The Dec 2025 source files were retired and would have been lost if Vijay hadn't preserved them — which he did, and they're now archived at [`docs/archive/2025-12-static-standin/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive/2025-12-static-standin).

✅ Current architecture verifiable. ≈ Migration timeline approximate.

---

## 2026-05-27 to 2026-05-28 — Claude Code era

Documented in full at [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md). Brief recap:

- **`www.ezziclarity.ca`** added as a second Custom Domain on Cloudflare Pages (previously HTTP 522'd due to a stale CNAME pointing at a dead origin).
- **WordPress remnants scrubbed**: `style.css` theme metadata header (`Theme Name: Ezzi Clarity, Version: 8.5.0, Text Domain: ezzi-clarity`), `class="static-site"` on 14 HTML pages, orphan `.page-{en,fr,ar}-services` CSS selectors, the `README_STATIC.txt` conversion note.
- **Project documentation surface added**: `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `ROADMAP.md`, the `docs/superpowers/` scaffold, `.gitignore`, GitHub About panel filled in.
- **GitHub Wiki built out** (this is what you're reading) with originally nine pages.
- **`v1.0.0` release tagged** — "Trilingual marketing site live", marking the current state as the first formal milestone.
- **Project History page revised** (2026-05-28) after Vijay provided the Dec 2025 source code — the timeline you've just read replaces an earlier approximate narrative that was substantially wrong about original framing.

✅ Fully documented in git history.

---

## Rejected directions and out-of-scope items

Some recurring discussions resulted in deliberate "not now" or "not ever" decisions:

### Blog system

Considered multiple times. Deferred because:

- Content cadence was uncertain — nothing worse than a blog with a six-month gap between posts.
- Risk of the section looking abandoned if cadence slipped.
- The practice's voice was more advisory than editorial; blog posts would have required a tone shift.

### Client portal / scheduling integration

Periodic discussions about booking flows, client intake forms, portal areas. Set aside in favor of a simple "Book a Call" link that hands off to whatever scheduling system the practice actually uses. Keeps the codebase lightweight; pushes scheduling complexity to a specialized tool.

### Over-automation

Several AI-generated content and design directions were deliberately rolled back because they felt generic, over-smoothed the tone, or lost emotional authenticity. The lesson recurred across image generation, copy drafts, and layout suggestions — and shaped how the May-2026 Claude Code collaboration was structured (brainstorm-first, spec-before-code, explicit "is this on the radar?" before adding features).

### Carrying dark mode forward

The Dec 2025 stand-in had full dark mode support. The post-WordPress site doesn't. Whether this was intentional or just lost in conversion isn't recorded. Adding it back would be straightforward — `prefers-color-scheme: dark` overrides for the current Sky / Peach / Cream tokens — but it's not on the [Roadmap](Roadmap).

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

- **🟢 Primary source (Dec 2025 stand-in):** Vijay preserved the actual production source files from the December 2025 site and provided them on 2026-05-28. Archived under `docs/archive/2025-12-static-standin/` in the main repo. This material is foundational evidence — the rest of the timeline is constructed around it.
- **≈ ChatGPT collaboration log:** Vijay also provided (2026-05-28) a long-form chronological reconstruction from ChatGPT, which had collaborated on the project at various points pre-May 2026. ChatGPT explicitly flagged most of its narrative as approximate. Claims that contradict the Dec 2025 primary source have been corrected; claims that are consistent with both the Dec 2025 source and the current codebase are accepted; claims that fill in transitional gaps (the v1→v8.5.0 WordPress iteration arc, the imagery overhaul, the About-portrait removal) are accepted with ≈ marking.
- **✅ Codebase verification:** the current `style.css`, HTML files, DNS records, and git history were inspected during the Wiki update on 2026-05-28 to confirm or refute specific claims.

If you have additional context that should be preserved here — old screenshots, archived versions of intermediate WordPress theme versions, brand-brief documents, anything that fills in the approximate sections — drop them into a Pull Request against the Wiki, or open an issue on the main repo with the material and a note about where it should land.
