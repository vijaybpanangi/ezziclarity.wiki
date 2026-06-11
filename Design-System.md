# Design System

All styling lives in a single global stylesheet (`/style.css`, ~1734 lines). The design system is defined at the top via CSS custom properties (tokens) and consumed throughout. There is no Tailwind, no SCSS, no design-system library — just plain CSS organized in well-commented sections.

This page documents the **Soft Modern design system** shipped on **2026-06-11**. See [Design history](#design-history) at the bottom for notes on earlier eras.

## Typography

Three font families, all loaded via valid top-of-file `@import` declarations in `style.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,600&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@1,9..144,400;1,9..144,600&display=swap');
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap');
```

Mid-file `@import` is invalid CSS and silently ignored by browsers — all three declarations sit at the very top of the file.

### Plus Jakarta Sans — workhorse

The primary typeface for body text, UI, navigation, and general headings. A humanist sans-serif that reads warmly across the three languages. Weights loaded: 400, 500, 600, 700, 800 (plus italic 400 and italic 600). Loaded with `display=swap` — no FOIT.

### Fraunces — serif accents (Latin pages only)

An italic optical-size variable serif used for signature accent phrases on English and French pages only. Applied to:

- `h1 em` — the emphasized phrase within H1 headings
- `.chapter-label` — the small label on home chapter-pair cards

**Not applied on Arabic pages**, where a Latin italic serif would be jarring. The token `--font-serif` holds the stack: `'Fraunces', Georgia, serif`.

### IBM Plex Sans Arabic — Arabic headings and buttons

Ensures Arabic text in headings and buttons renders in a purpose-built Arabic typeface rather than falling back to the Latin font stack. The token `--font-arabic` holds the stack: `'IBM Plex Sans Arabic', 'Plus Jakarta Sans', sans-serif`.

### Type scale and weights

- **Base size:** 16px (`font-size: 16px` on `html, body`).
- **Headings:** 600–800 weight; tight `letter-spacing: -0.03em`; `line-height: 1.12`.
- **Body / UI:** 400 weight; `line-height: 1.65–1.72`.
- **`.eyebrow` / chip eyebrows:** 500 weight, letter-spacing, small uppercase — used as section labels ("Our Approach", etc.). In the Soft Modern system these are rendered as chips (`<span class="eyebrow chip">`).
- **`.chapter-label`:** receives Fraunces italic on Latin pages.
- **`.serif-lead`:** a serif lead paragraph style for the Books page intro (Fraunces italic).

## Color palette

The palette has three families, each with multiple stops, plus a neutral ink scale and glass/surface tokens. All declared in `:root`.

### Primary — Sky Blue

| Token | Hex | Use |
|---|---|---|
| `--sky` | `#5B8FA8` | Base — primary buttons, links, accents |
| `--sky-mid` | `#4A7A93` | Hover states |
| `--sky-dark` | `#3A6478` | Strong emphasis, headings on light backgrounds |
| `--sky-light` | `#A8D4E6` | Soft accents, decorative shapes |
| `--sky-pale` | `#E8F4FA` | Section backgrounds, card backgrounds |
| `--sky-xpale` | `#F2FAFD` | Subtle wash, used in `--wash` gradient |

### Accent — Warm Peach

| Token | Hex | Use |
|---|---|---|
| `--peach` | `#E8835A` | Base accent |
| `--peach-mid` | `#D4704A` | Hover states |
| `--peach-light` | `#F2A882` | Soft accents |
| `--peach-pale` | `#FAE8DF` | Pale background variant |
| `--peach-xpale` | `#FEF5F1` | Subtle wash, used in `--wash` gradient |

### Neutrals — Warm Cream

| Token | Hex | Use |
|---|---|---|
| `--cream` | `#F7F4EE` | Primary background |
| `--cream-mid` | `#EDE9E0` | Secondary surfaces |
| `--cream-dark` | `#DDD8CC` | Borders, dividers in cream contexts |
| `--white` | `#FFFFFF` | Pure white (rare direct use; `--wash` gradient covers most pages) |

### Borders

| Token | Hex |
|---|---|
| `--border` | `#E3DDD0` |
| `--border-mid` | `#CEC8BA` |

### Ink (text colors)

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#1e1c18` | Headlines, primary text |
| `--ink-mid` | `#3a3830` | Body text |
| `--ink-soft` | `#5e5c54` | Secondary text |
| `--ink-muted` | `#7a7870` | Meta text, footnotes |
| `--ink-pale` | `#9e9b94` | Disabled, very-low-emphasis |

### Shadows

| Token | Value |
|---|---|
| `--shadow-sm` | `0 1px 4px rgba(30,28,24,0.07)` |
| `--shadow-md` | `0 4px 16px rgba(30,28,24,0.10)` |
| `--shadow-lg` | `0 12px 36px rgba(30,28,24,0.13)` |
| `--shadow-btn` | `0 4px 14px rgba(91,143,168,0.35)` |
| `--shadow-peach` | `0 4px 14px rgba(232,131,90,0.30)` |

Shadow tints use the ink color (not pure black) so they harmonize with the warm palette.

### Glass surface tokens (Soft Modern additions)

The redesign introduced a glass-surface layer used on cards, buttons, and the header:

| Token | Value | Use |
|---|---|---|
| `--glass` | `rgba(255,255,255,0.85)` | Standard glass card/button background |
| `--glass-strong` | `rgba(255,255,255,0.92)` | Higher-opacity glass (e.g. header pill) |
| `--glass-border` | `rgba(227,221,208,0.8)` | Semi-transparent border on glass surfaces |
| `--shadow-glass` | `0 14px 34px -18px rgba(58,100,120,0.30)` | Standard glass shadow |
| `--shadow-glass-lg` | `0 24px 56px -24px rgba(58,100,120,0.35)` | Large glass shadow |

### Gradient page wash

| Token | Value |
|---|---|
| `--wash` | `linear-gradient(165deg, #FFFFFF 0%, var(--sky-xpale) 38%, #FFFFFF 68%, var(--peach-xpale) 100%)` |

Applied as `background` on `body` — gives every page a subtle diagonal sky-to-peach gradient instead of a flat white.

## Layout tokens

| Token | Value | Notes |
|---|---|---|
| `--font-main` | `'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif` | Primary font stack |
| `--font-serif` | `'Fraunces', Georgia, serif` | Serif accent stack |
| `--font-arabic` | `'IBM Plex Sans Arabic', 'Plus Jakarta Sans', sans-serif` | Arabic stack |
| `--container` | `1140px` | Max-width wrapper |
| `--header-h` | `88px` | Header height reference |

### Radii

| Token | Value |
|---|---|
| `--r-sm` | `6px` |
| `--r-md` | `10px` |
| `--r-lg` | `16px` |
| `--r-xl` | `24px` — added in Soft Modern redesign |
| `--r-xxl` | `28px` — added in Soft Modern redesign |
| `--r-pill` | `999px` |

## Components

The stylesheet is organized in section-banner-comment blocks (`/* ============= */`). Each section handles a clear component family.

### Page chrome

- **`.container`** — max-width wrapper used inside every section.
- **`header.site-header`** — floating frosted-pill header. Uses `backdrop-filter: blur(…)` with glass-surface tokens. A `@supports` rule provides a solid fallback on browsers without backdrop-filter support. Mobile drawer alignment was corrected alongside the new header shape.
- **`.brand`** — logo + wordmark on the left of the header.
- **`.main-nav`** — in-page nav (Home, About, Consulting, Books, Resources, Contact).
- **`.nav-link`** / **`.nav-active`** — individual nav links; `.nav-active` marks the current page.
- **`.lang-switch`** — language pills (EN / FR / AR).
- **`.header-cta`** — the "Book a Call" / "Book an Intro Call" button in the header; now uses glass-button style.
- **`.nav-toggle`** — hamburger button (mobile only).
- **`.mobile-nav`** — slide-in drawer (mobile only, after hamburger tap).

### Hero

- **`.hero`** — top section on language home pages: big headline + copy + CTAs + visual.
- **`.hero-inner`** — two-column layout (copy left, visual right).
- **`.hero-copy`** — text column.
- **`.hero-visual`** — image container.
- **`.hero-panel::before`** — the soft ambient blob behind the hero. The `.hero-panel` sets `isolation: isolate` so the blob stays within the stacking context.
- **`.hero-card`** — small aside ("Who We Work With") next to the hero visual.
- **`.hero-footnote`** — small disclaimer line beneath the CTAs.

### Trust chips

The previous horizontal trust bar (`.trust-bar` / `.trust-item`) was replaced with a floating-chip layout:

- **`.trust-chips`** — wrapping container for the floating chips.
- **`.trust-chip`** — individual chip, styled with glass surface and pill radius.

### Sectioning

- **`.section`** — standard content section with vertical padding.
- **`.section-alt`** — alternate-background section (cream-pale).
- **`.section-header`** — wrapper for eyebrow + `<h2>` + lead paragraph.
- **`.eyebrow`** — small uppercase label above section headings. In Soft Modern, rendered as a chip (`<span class="eyebrow chip">`).

### Glass cards and buttons

All primary cards and CTA buttons use glass-surface tokens:

- **`.card`** — base glass card: `background: var(--glass)`, `border: 1px solid var(--glass-border)`, `box-shadow: var(--shadow-glass)`.
- **`.card--accent`** — accent variant.
- **`.card-tag`** — small label inside a card.
- **`.btn-primary`** — primary action button with glass surface and `--shadow-btn`.
- **`.btn-secondary`** — secondary action (transparent with sky border).
- **`.btn-lg`** — large size variant.

### Palette-tint image overlays

All framed imagery carries a color overlay using CSS `mix-blend-mode: multiply` with a sky or peach tint — achieved via `::after` pseudo-elements or wrapper divs carrying the palette color at reduced opacity.

### Inset gradient CTA panel

The bottom-of-page call-to-action area is an inset panel with a gradient fill rather than a flat-color block. Uses a combination of sky/peach palette stops and a subtle inner shadow.

### Home chapter pair

- **`.chapter-pair`** — side-by-side wrapper for the "We advise / We write" two-chapter home layout (at wider viewports).
- **`.chapter-card`** — individual chapter card within the pair. Carries Fraunces italic `.chapter-label` on Latin pages.

### About columns

- **`.about-story-grid`** — two-column grid splitting story content and founder details.
- **`.about-col`** — individual column within the story grid.
- **`.founder-frame`** — the founder portrait container. Currently holds a gradient placeholder frame (`arva-portrait.png` can be dropped in as an opt-in later).

### Consulting timeline

The process / how-it-works block on the Consulting page is a stepped vertical timeline rather than a card grid. Individual steps carry ordinal labels and connector lines.

### Books

- **`.serif-lead`** — a Fraunces italic lead paragraph for the Books page intro section.

### Grids

- **`.grid`** — base grid wrapper.
- **`.grid-3`** — three-column grid (collapses to one column on mobile).
- **`.grid-2`** — two-column grid.

### Footer

Hand-written per page (no shared partial) but follows a single visual pattern: muted background, copyright line, optional links.

## Motion

Scroll-reveal animations use an `IntersectionObserver` snippet included in each page's inline `<script>`. When an element with the `.reveal` class enters the viewport, `.is-visible` is added; CSS transitions fire on that class.

Motion is double-gated:

1. **CSS gate:** `@media (prefers-reduced-motion: reduce)` in the `/* MOTION */` section disables transitions/animations.
2. **JS gate:** the IntersectionObserver snippet checks `window.matchMedia('(prefers-reduced-motion: reduce)').matches` and skips observer setup entirely if true.

Users who prefer no motion get a fully static experience with no layout shift from `.reveal` elements.

## RTL / Arabic

Arabic pages (`<html lang="ar" dir="rtl">`) carry extension rules throughout the stylesheet:

- **Letter-spacing reset:** `letter-spacing: 0` — Latin letter-spacing applied to Arabic text looks wrong; this overrides it on all Arabic text elements.
- **Color-only em accents:** the Fraunces italic serif accent is not applied on AR pages. `h1 em` within `.lang-ar` context gets a color highlight only (peach or sky), no font-family change.
- **Arabic font on headings and buttons:** `font-family: var(--font-arabic)` applied to heading and button selectors within Arabic context. This was the key omission before the Soft Modern redesign; Arabic buttons were previously falling back to Plus Jakarta Sans.
- **`.lang-switch` stays LTR** even inside RTL pages (`dir="ltr"` on the lang-switch container so the EN/FR/AR pills display correctly).

## Responsive rules

A single breakpoint at the bottom of `style.css`:

```css
@media (max-width: ~640px) {
  /* mobile overrides */
}
```

Mobile changes typically:

- Stack the nav vertically (hamburger drawer pattern).
- Collapse `.grid-3` and `.grid-2` to one column.
- Reduce hero typography size.
- Stack the hero into one column (copy above visual).
- Make CTAs full-width.
- Collapse `.chapter-pair` to a stacked single column.

## Accessibility scaffolding

The site has good a11y bones; preserve them on edits:

- **`.skip-link`** — keyboard skip-to-content link, visually hidden until focused.
- **`aria-label`** on the brand link, navigation, and language switcher.
- **`aria-expanded`** on the hamburger button.
- **`aria-hidden`** on the closed mobile nav drawer.
- **`aria-current="true"`** on the active language pill.
- Empty `alt=""` for decorative images; descriptive `alt` for content-bearing ones.

## What's NOT in the design system

- No icon font, no SVG sprite. Icons are inline SVGs or PNG images in `assets/images/`.
- No dark mode. The palette is warm-light only.
- No design tokens for spacing (rem/em used directly).

## When you touch the design

Change tokens in `:root`, not individual component rules. If you want all hover states slightly darker, adjust the `-mid` and `-dark` token values rather than every selector. If you want the corner radius bigger everywhere, change the radius token once.

If you find yourself wanting to override a token in a specific component, ask whether the token's value is wrong or the component is exceptional. Token changes ripple correctly; component overrides accumulate as technical debt.

## Design history

The current Soft Modern system (2026-06-11) is the third documented visual era of the site:

- **Soft Modern (2026-06-11, current):** Sky/Peach/Cream palette with glass surfaces, gradient wash, Fraunces serif accents, floating pill header, chip eyebrows, and the component vocabulary documented above.
- **Sky/Peach/Cream static era (2026-05-28 → 2026-06-10):** The same palette and Plus Jakarta Sans, but without glass tokens, without Fraunces or IBM Plex Sans Arabic, and with a flat header and plain eyebrows. This was the look at the `v1.0.0` release. What was actually rendered in this period, however, was subtly wrong: a stale `/* V8.5 REVAMP OVERRIDES */` CSS block (a navy/teal/coral palette from the WordPress era) sat at the bottom of `style.css` and partially overrode the Sky/Peach/Cream system. That block also carried an `@import` for the Sora font placed in the middle of the file — an invalid position that browsers silently ignore, meaning Sora never actually loaded. The entire V8.5 block was removed in the Soft Modern redesign; the valid top-of-file `@import` declarations now exclusively govern font loading.
- **Earlier archived eras:** The WordPress Liquid Glass theme (Dec 2025, royal-blue palette, `backdrop-filter` glass on every surface), the static stand-in (Dec 2025, sky→indigo gradient, dark-mode support, Inter + Playfair Display), and the WordPress `v3.0.0` / `v8.5.0` themes (Plus Jakarta Sans + Sky/Peach/Cream established). Archives live in [`docs/archive/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/archive) and the [Project History](Project-History) wiki page tells the full story.
