# Design System

All styling lives in a single global stylesheet (`/style.css`, ~1650 lines). The design system is defined at the top via CSS custom properties (tokens) and consumed throughout. There is no Tailwind, no SCSS, no design-system library — just plain CSS organized in well-commented sections.

## Typography

**Plus Jakarta Sans** — a humanist sans-serif from Google Fonts. Imported at the top of `style.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,600&display=swap');
```

Weights loaded: 400, 500, 600, 700, 800, plus italic 400 and italic 600.

The choice was deliberate: Plus Jakarta Sans reads warmly across the three languages (Latin, Latin extended for French diacritics, and decent Arabic fallback handling via the system stack). It has personality without being decorative. Headlines look confident at scale; body text is comfortable at small sizes.

The font is loaded via `display=swap` so text appears in a system fallback while the web font downloads, then swaps in once ready. No FOIT.

### Type scale and weights

Headings use 600–800 weight (depending on emphasis); body and UI text uses 400. The `.eyebrow` label class uses 500 with letter-spacing for the small uppercase labels above section headings ("Educational Consulting · Ontario", "Our Approach", "Service Overview", etc.).

## Color palette

The palette has three families, each with multiple stops, plus a neutral ink scale. All declared in `:root`:

### Primary — Sky Blue

The brand's primary color. Calm, professional, water-and-sky associations.

| Token | Hex | Use |
|---|---|---|
| `--sky` | `#5B8FA8` | Base color — primary buttons, links, accents |
| `--sky-mid` | `#4A7A93` | Hover states, slightly deeper |
| `--sky-dark` | `#3A6478` | Strong emphasis, headings on light backgrounds |
| `--sky-light` | `#A8D4E6` | Soft accents, decorative shapes |
| `--sky-pale` | `#E8F4FA` | Section backgrounds, card backgrounds |
| `--sky-xpale` | `#F2FAFD` | Subtle wash, page backgrounds in light variants |

### Accent — Warm Peach

The complementary accent. Warmth balancing the sky's coolness — used for highlights, secondary buttons, and emotional moments (the "feels like" section, callout cards).

| Token | Hex | Use |
|---|---|---|
| `--peach` | `#E8835A` | Base accent |
| `--peach-mid` | `#D4704A` | Hover states |
| `--peach-light` | `#F2A882` | Soft accents |
| `--peach-pale` | `#FAE8DF` | Pale background variant |
| `--peach-xpale` | `#FEF5F1` | Subtle wash |

### Neutrals — Warm Cream

A cream / off-white palette instead of pure white. Warmer, easier on the eye, ties the cool sky and warm peach together.

| Token | Hex | Use |
|---|---|---|
| `--cream` | `#F7F4EE` | Primary background |
| `--cream-mid` | `#EDE9E0` | Secondary surfaces |
| `--cream-dark` | `#DDD8CC` | Borders, dividers in cream contexts |
| `--white` | `#FFFFFF` | Pure white when needed (rare) |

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

Shadow tints use the ink color (not pure black) so they harmonize with the warm palette.

## Layout tokens

| Token | Value | Notes |
|---|---|---|
| `--font-main` | `'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif` | Font stack with system fallback |

## Components

The stylesheet is organized in section-banner-comment blocks. Each section handles a clear component family:

### Page chrome

- **`.container`** — max-width wrapper used inside every section. Centers content and applies horizontal padding.
- **`header.site-header`** — the top bar with brand, nav, language switch, and "Book a Call" CTA.
- **`.brand`** — the logo + wordmark on the left of the header.
- **`.main-nav`** — the in-page nav (Home, About, Services, Resources, Contact).
- **`.nav-link`** — individual nav links. `.nav-active` marks the current page.
- **`.lang-switch`** — the language pills (EN / FR / AR).
- **`.header-cta`** — the "Book a Call" / "Book an Intro Call" button in the header.
- **`.nav-toggle`** — the hamburger button (shown only on mobile).
- **`.mobile-nav`** — the slide-in drawer (shown only on mobile after hamburger tap).

### Hero

- **`.hero`** — the top section on language home pages with the big headline + supporting copy + CTAs + visual.
- **`.hero-inner`** — two-column layout (copy left, visual right) inside the hero.
- **`.hero-copy`** — the text column.
- **`.hero-visual`** — the image container.
- **`.hero-card`** — the small aside ("Who We Work With") next to the hero visual.
- **`.hero-footnote`** — the small disclaimer line beneath the CTAs.

### Sectioning

- **`.section`** — standard content section with vertical padding.
- **`.section-alt`** — alternate-background section (cream-pale).
- **`.section-header`** — wrapper for `.eyebrow` + `<h2>` + lead paragraph.
- **`.eyebrow`** — the small uppercase label above section headings.

### Cards

- **`.card`** — base card with shadow, padding, rounded corners.
- **`.card--accent`** — accent variant (slightly more visible border or background).
- **`.card-tag`** — the small label inside a card (e.g., "Clarity", "Experience", "Structure").
- **`.service-card`** — the bigger service card with image, body, and CTA.
- **`.card-inst`**, **`.card-stud`**, **`.card-empl`** — variants for institutional / student / employer service cards. Each has its own image-crop tweaks.
- **`.svc-pill`** — the small "Institutions" / "Students" / "Employers" badge inside a service card.

### Grids

- **`.grid`** — base grid wrapper.
- **`.grid-3`** — three-column grid (collapses to one column on mobile).
- **`.grid-2`** — two-column grid.

### Page-specific hooks

Some inner pages have `<body class="page-resources">` so resource-specific tweaks can be scoped. The CSS contains `.page-resources .service-card-img` and a few related rules. Other page-specific body classes (`.page-en-services`, etc.) were removed during the 2026-05-28 WP cleanup because they were referenced in CSS but never applied in HTML.

### Buttons

- **`.btn-primary`** — primary action (sky base, white text, hover deepens).
- **`.btn-secondary`** — secondary action (transparent with sky border).
- **`.btn-lg`** — large size variant.

### Trust bar

- **`.trust-bar`** — the horizontal bar below the hero showing credibility signals (location, credential, audience scope, languages).
- **`.trust-item`** — individual chip inside the trust bar.

### Footer

- The footer is hand-written per page (no shared partial) but follows a single visual pattern: muted background, copyright line, optional links.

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
- No design tokens for spacing (we use rem/em directly). A future improvement, not a current pattern.
- No motion / transition tokens. Transitions are written inline in component rules.

## When you touch the design

A general rule: change tokens in `:root`, not individual component rules. If you want all hover states slightly darker, adjust the `-mid` and `-dark` token values rather than every selector. If you want the corner radius bigger everywhere, find the radius declaration and change it once.

If you find yourself wanting to override a token in a specific component, ask whether the token's value is wrong or the component is exceptional. Token changes ripple correctly; component overrides accumulate as technical debt.
