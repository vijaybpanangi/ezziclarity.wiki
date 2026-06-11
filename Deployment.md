# Deployment

The site is hosted on **Cloudflare Pages**, connected to the `vijaybpanangi/ezziclarity` GitHub repo. Pushes to `main` trigger an automatic build and rollout. There is no separate staging or preview environment in active use beyond Cloudflare's per-commit preview URLs.

## The auto-deploy flow

1. You push commits to the `main` branch on GitHub.
2. GitHub notifies Cloudflare Pages via the integration that's set up on the project.
3. Cloudflare Pages spawns a build environment, clones the repo at the new commit, and runs the build.
4. **Build step:** none. This project has no `package.json`, no build command. Cloudflare detects "no framework, no build" and skips straight to deploy.
5. **Deploy step:** Cloudflare uploads any changed files to its global edge network. Already-uploaded files are deduplicated.
6. The new version goes live at `ezziclarity.ca`, `www.ezziclarity.ca`, and the per-commit preview URL (`https://<commit-hash>.ezziclarity.pages.dev`).

Typical end-to-end time: **~25–30 seconds** from `git push` to live.

## Custom domains

The Pages project has **two custom domains** configured, both pointing to the same deployment:

| Domain | Purpose | Status |
|---|---|---|
| `ezziclarity.ca` | Apex / canonical | Active, SSL provisioned automatically |
| `www.ezziclarity.ca` | www mirror | Active, serves identical content to apex |

Both were added via Cloudflare dashboard → `ezziclarity` Pages project → Custom Domains → Set up a custom domain. Cloudflare auto-created the DNS records (a `CNAME` pointing to the Pages deployment endpoint, plus SSL certificate provisioning).

### The `www` story

Before 2026-05-28, `www.ezziclarity.ca` returned **HTTP 522** (Cloudflare reached the origin but the origin didn't respond). The root cause was a stale CNAME record from an earlier domain setup. Adding `www.ezziclarity.ca` as a second custom domain on the Pages project required deleting the conflicting CNAME first — Cloudflare's UI surfaced "Hostname already has externally managed DNS records (A, CNAME, etc). Delete them first" — and then accepting the dashboard's offer to auto-create the correct mapping. Story logged in [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md).

### Canonical URL — deferred

Right now both `ezziclarity.ca` and `www.ezziclarity.ca` serve identical content. There is **no canonical URL chosen** — no 301 redirect from one to the other. This is listed in the [Roadmap](Roadmap) as an item to add: a Cloudflare Redirect Rule mapping `www.*` to the apex, preserving path and query, status 301.

Why it's deferred: both URLs work; the SEO concern (duplicate-content indexing) is minor for a small marketing site, and the fix is a 30-second dashboard task that can happen anytime.

## DNS

DNS for `ezziclarity.ca` is managed by Cloudflare. The current records (as of 2026-05-28):

| Name | Type | Content | Purpose |
|---|---|---|---|
| `ezziclarity.ca` | TXT | `v=spf1 include:_spf.wpcloud.com ~all` | **Legacy** — leftover from WordPress.com hosting era. Listed in roadmap for cleanup. |
| `_dmarc.ezziclarity.ca` | TXT | `v=DMARC1;p=none;` | **Legacy** — DMARC in monitor-only mode. To be tightened when email is migrated. |
| `ezziclarity.ca` | CNAME | (managed by Cloudflare Pages) | Routes apex traffic to the Pages deployment. |
| `www.ezziclarity.ca` | CNAME | (managed by Cloudflare Pages) | Routes www traffic to the Pages deployment. |

The two TXT records are about **email**, not the website. They authorize WordPress.com mail servers to send mail as `@ezziclarity.ca` (the SPF) and declare a no-action DMARC policy. Since the site no longer runs on WordPress.com, these are misleading and should be replaced when email is migrated to iCloud+ Custom Email Domain — see the [Roadmap](Roadmap).

## The `_redirects` file

At the repo root is a small `_redirects` file using Cloudflare-Pages / Netlify syntax:

```
/home /en/ 301
/about /en/about/ 301
/services /en/consulting/ 301
/resources /en/resources/ 301
/contact /en/contact/ 301

/en/services    /en/consulting/        301
/fr/services    /fr/conseil/           301
/ar/services    /ar/consulting/        301
/en/services/*  /en/consulting/:splat  301
/fr/services/*  /fr/conseil/:splat     301
/ar/services/*  /ar/consulting/:splat  301
```

The first block maps short URLs to the English versions (the default), useful when the practice shares a link like "go to /contact". The second block provides 301 redirects from the old per-language `/services` paths to the current `/consulting` and `/conseil` paths — in place since the 2026-06-08 two-pillar restructure. Format is `<from> <to> <status>` per line.

To add a new rule, edit `_redirects`, commit, push. Cloudflare's build step picks up the file and applies the rules at the edge.

To test redirects, use `curl -I` against the URL:

```bash
curl -I https://ezziclarity.ca/services
# expect HTTP 301 with Location: /en/consulting/
```

## Build settings

In Cloudflare Pages → `ezziclarity` project → Settings → Builds & deployments:

- **Framework preset:** None
- **Build command:** _(empty)_
- **Build output directory:** `/` (the repo root)
- **Root directory:** _(empty / repo root)_
- **Environment variables:** None

These are managed in the Cloudflare dashboard, not in a repo config file. If you ever need infrastructure-as-code parity (so a fresh re-creation of the Pages project would pick up the same settings automatically), the option is to add a `wrangler.toml` or similar — but it would require migrating from Pages to Workers with Static Assets (the same approach used on sibling project `awonderfullife`). That's a bigger move than warranted right now.

## What gets served, what doesn't

Cloudflare Pages serves **every file in the repo root** at the corresponding URL path. There is no `.assetsignore`-style exclusion for Pages (that's a Workers feature). So:

- `/README.md` → publicly fetchable at `https://ezziclarity.ca/README.md`
- `/CLAUDE.md` → publicly fetchable
- `/CHANGELOG.md` → publicly fetchable
- `/ROADMAP.md` → publicly fetchable
- `/docs/superpowers/...` → publicly fetchable
- `/wrangler.jsonc` (if it existed) → would be publicly fetchable

None of these contain secrets, so it's a tidiness concern, not a security one. The accepted tradeoff: documentation is human-readable, accessible from anywhere, and if a search engine indexes it that's fine for a small marketing site.

(The sibling `awonderfullife` repo uses Cloudflare Workers with Static Assets and a `.assetsignore` to hide internals from the public deploy. That mechanism doesn't exist on Pages.)

## Per-commit and branch preview URLs

Every commit to `main` gets its own preview URL of the form `https://<8-char-commit-hash>.ezziclarity.pages.dev`. In addition, **every branch automatically gets its own preview deployment** on Cloudflare Pages. The branch preview URL follows the pattern `https://<branch-name>.<pages-subdomain>.pages.dev` (with non-alphanumeric characters normalized). These are useful for:

- Verifying a change before it propagates to the production custom domain.
- Sharing a "preview of the next version" link without committing to a deploy.
- Diff-checking against the previous version (open both preview URLs side by side).
- PR sign-off — the redesign branch (`redesign/soft-modern`) was reviewed and approved against its branch preview URL before merging.

Preview URLs persist for the lifetime of the Pages project (Cloudflare keeps the history).

## Rolling back

If a deploy goes wrong:

1. Cloudflare Pages → `ezziclarity` project → Deployments tab.
2. Find the last good deployment.
3. Click the menu next to it → **Rollback to this deployment**.

The rollback is instant — Cloudflare doesn't have to rebuild; it just points the production domain back at the older deployment.

Alternatively, you can rollback via git (`git revert <bad-commit>` and push). That's cleaner because it keeps git history consistent with what's deployed, but it requires another build cycle (~30 seconds).

## Monitoring

There is no formal monitoring on the site. The Cloudflare dashboard surfaces basic metrics (request count, bandwidth, error rate) under Analytics. For a static marketing site of this scale, that's adequate.

If you ever need more — uptime alerts, error rate alerts, real-user monitoring — Cloudflare Web Analytics is the easy add (free, no JavaScript snippet beyond their standard one). UptimeRobot or BetterStack would be the external-monitoring options.

## Local preview

Before pushing, preview locally:

```bash
cd /path/to/ezziclarity
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Click through every language, every section, hit the gateway, switch between languages, test the mobile nav (resize the browser narrow), test the language switcher on RTL pages.

This catches most issues before they hit production. The deploy is fast enough that you *can* push and verify on the live URL, but local preview is faster (no 30-second wait) and doesn't pollute the deploy history with "fix typo" commits.
