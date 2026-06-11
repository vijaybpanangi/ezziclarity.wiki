# Ezzi Clarity — Project Wiki

> *Clear paths. Confident decisions.*

This Wiki is a long-form companion to the [main repo](https://github.com/vijaybpanangi/ezziclarity). The repo's `README.md`, `CLAUDE.md`, `CHANGELOG.md`, and `ROADMAP.md` are the canonical source of truth for anything operational; the Wiki is where the *reasoning*, *context*, and *narrative* live — material that would otherwise bloat the repo home or sit awkwardly inside Markdown files next to code.

The live site is at **[ezziclarity.ca](https://ezziclarity.ca)**.

## What you'll find here

| Page | What it covers |
|---|---|
| [About Ezzi Clarity](About-Ezzi-Clarity) | The educational consulting practice — audiences served, services offered, the founder, the disclaimer |
| [Site Architecture](Site-Architecture) | The trilingual EN / FR / AR layout, RTL handling, relative-path depth, how the language gateway works |
| [Design System](Design-System) | Soft Modern design system (2026-06-11): three-font stack, Sky / Peach / Cream palette + glass tokens, full component vocabulary |
| [Editing Workflow](Editing-Workflow) | The triplicate-maintenance reality, how to add a page, how to add a language, the URL-slug convention |
| [Deployment](Deployment) | Cloudflare Pages auto-deploy, custom domain setup, `_redirects` file, the apex/www split |
| [Project History](Project-History) | WordPress-theme origin, conversion to static, the May 2026 cleanup |
| [Roadmap](Roadmap) | Email migration to iCloud+ Custom Email Domain, www → apex canonical redirect |
| [AI-Assisted Development](AI-Assisted-Development) | How this project is maintained with Claude Code — the brainstorm → spec → plan → execute workflow, the documentation system, the memory layer |

## Quick orientation

- **Tech stack:** plain static HTML + one CSS file (`style.css`, ~1650 lines, Plus Jakarta Sans). No build system, no framework, no JavaScript bundle. Each page is hand-written.
- **Languages:** three fully-localized trees — English (`/en/`), French (`/fr/` with translated slugs), Arabic (`/ar/` with RTL layout). Six pages per language: home, about, consulting, books, resources, contact. A root `/index.html` is the language gateway.
- **Deploy target:** Cloudflare Pages. Push to `main` → auto-build → live within ~30 seconds.
- **Live at:** [ezziclarity.ca](https://ezziclarity.ca) (and `www.ezziclarity.ca` as a second custom domain, mirroring the apex).

The site received a full visual refresh on **2026-06-11** — the [Soft Modern redesign](Design-System): glass surfaces, gradient page wash, floating frosted-pill header, Fraunces serif accents, and an updated component vocabulary. Copy and page structure are unchanged.

## Where things live

| Looking for... | Open... |
|---|---|
| What the site is, how to preview/deploy | [`README.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/README.md) |
| Operating notes for Claude sessions | [`CLAUDE.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CLAUDE.md) |
| Past — what has shipped, in chronological order | [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md) |
| Future — planned work and deferred items | [`ROADMAP.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/ROADMAP.md) |
| Design specs and implementation plans | [`docs/superpowers/`](https://github.com/vijaybpanangi/ezziclarity/tree/main/docs/superpowers) |
| Context for why decisions were made | This Wiki |

## Reading order

If you're new to the project, the gentle on-ramp is:

1. [About Ezzi Clarity](About-Ezzi-Clarity) — what the practice does
2. [Site Architecture](Site-Architecture) — how the site is organized
3. [Editing Workflow](Editing-Workflow) — what you'll actually do day-to-day if you maintain it

Everything else is reference material you can dip into as needed.
