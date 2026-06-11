# Roadmap

This page mirrors the canonical [`ROADMAP.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/ROADMAP.md) in the repo with additional context. The repo file is the source of truth; this Wiki page is the long-form companion.

Items have no fixed timeline — they're surfaced so any future session (Vijay's, a contractor's, or a Claude's) sees the gaps and can pick them up at the right moment. Once an item ships, it moves to [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md).

---

## 1. Email setup — migrate to iCloud+ Custom Email Domain

### Current state

DNS for `ezziclarity.ca` still carries WordPress.com-era email records:

```
ezziclarity.ca        TXT    "v=spf1 include:_spf.wpcloud.com ~all"
_dmarc.ezziclarity.ca TXT    "v=DMARC1;p=none;"
```

The SPF authorizes WordPress.com mail servers to send mail as `@ezziclarity.ca`. The DMARC is in monitor-only mode (`p=none`, no enforcement, no reporting).

The site has moved off WordPress.com (it's now on Cloudflare Pages), but the **email path was never updated**. If anyone is sending mail from `@ezziclarity.ca` today, it's going through whatever was set up before — likely still tied to WordPress.com infrastructure, or possibly nothing.

### Why this matters

Two issues:

1. **Misleading SPF.** A receiving mail server doing SPF checks will accept mail from WordPress.com's servers as authentic ezziclarity.ca mail. If WordPress.com is no longer the actual sender, the SPF is wrong but not harmful (no mail is being sent, so nothing to misauthenticate). If WordPress.com *is* still the sender (e.g., a leftover WP.com account is forwarding), this works but is brittle.

2. **No real DMARC protection.** `p=none` means a spoofer pretending to be `@ezziclarity.ca` can still get their mail delivered without any signal to receivers that something's wrong. For a professional consulting practice, having `@ezziclarity.ca` spoofable is a reputational risk.

### The plan

**Step 1 — Verify current email state.**

- Open Cloudflare dashboard → ezziclarity.ca → DNS → Records.
- Check whether MX records exist (they don't appear in the audit captured during the May 2026 work).
- Send a test email to a known address like `info@ezziclarity.ca` from a personal account. See if it bounces, gets accepted, or sits silently.
- If nothing is configured, the SPF/DMARC are doing nothing harmful but nothing useful either.

**Step 2 — Migrate to iCloud+ Custom Email Domain.**

Vijay has an existing **iCloud+ family subscription** which includes Custom Email Domain support — up to **5 domains, 3 email addresses per domain**. `ezziclarity.ca` would be one of those domains (the sibling `awonderfullife.ca` could be a second).

The Apple flow:

1. In **Apple iCloud Settings → iCloud+ → Custom Email Domain**, click "Add a domain you own."
2. Enter `ezziclarity.ca`.
3. Apple provides a list of DNS records to add at the domain's authoritative DNS (Cloudflare, in this case):
   - **MX** records — typically `mx01.mail.icloud.com` (priority 10) and `mx02.mail.icloud.com` (priority 10).
   - **TXT** verification record — a string Apple generates, must be added at the apex.
   - **SPF** — `v=spf1 include:icloud.com ~all`. This **replaces** the existing `_spf.wpcloud.com` entry. Don't keep both — only one SPF record can exist per domain.
   - **DKIM** — typically a CNAME at `selector._domainkey.ezziclarity.ca` pointing to Apple's DKIM endpoint. Apple provides the exact selector and target.
4. Add each record at Cloudflare DNS → Records → Add Record. Cloudflare will warn if any record conflicts; resolve the SPF conflict by replacing the wpcloud entry.
5. Back in Apple iCloud, click "Verify" to confirm Apple sees the records.
6. Configure email aliases — e.g., `arva@ezziclarity.ca`, `info@ezziclarity.ca`, `postmaster@ezziclarity.ca`. Each alias routes to a chosen iCloud inbox (Vijay's, Arva's, or a family member's).
7. **Test inbound** — send to `arva@ezziclarity.ca` from a Gmail account. Verify it arrives.
8. **Test outbound** — set the iCloud account to send-as `arva@ezziclarity.ca`. Send a message to an external Gmail and verify it arrives without spam classification.

**Step 3 — Tighten DMARC.**

After mail is flowing reliably:

1. Update the DMARC TXT record from `v=DMARC1;p=none;` to something stricter:
   - First week: `v=DMARC1; p=quarantine; rua=mailto:postmaster@ezziclarity.ca` — quarantine non-aligned mail, send aggregate reports to a postmaster mailbox.
   - After monitoring for a week: `v=DMARC1; p=reject; rua=mailto:postmaster@ezziclarity.ca` — reject non-aligned mail outright.

2. Set up `postmaster@ezziclarity.ca` as an alias forwarding to a real human inbox so DMARC reports are seen.

### Risks / things to know

- **iCloud+ family plan caps at 5 domains.** Headroom is fine right now (this would be domain #1 of 5).
- **DKIM is required for good deliverability.** Don't skip it — without DKIM, recipients will see "no DKIM signature" warnings and may route to spam.
- **The 3-addresses-per-domain limit** means careful planning if you want many aliases. You can route multiple incoming addresses to one inbox using catch-all-style aliases, but those count against the limit too.
- **DMARC at `p=reject` is the goal but only after monitoring.** Premature `p=reject` can block legitimate mail if any sender is misconfigured.

### Same plan applies to awonderfullife.ca

The sibling site has identical DNS leftovers (same `_spf.wpcloud.com` SPF, same `_dmarc` p=none record). The two migrations can be done back-to-back — same iCloud+ family subscription, same Apple flow, same Cloudflare DNS pattern.

---

## 2. `www → apex` canonical redirect

### Current state

Both `https://ezziclarity.ca/` and `https://www.ezziclarity.ca/` resolve and serve **byte-identical content** (verified via SHA-256 hash compare during the 2026-05-28 work). Cloudflare Pages routes both hostnames to the same deployment.

But there's no **canonical URL** chosen. Either form is equally valid.

### Why this matters (a little)

- **Search engines** may index both versions and split signals — `ezziclarity.ca/services` and `www.ezziclarity.ca/services` look like two URLs to Google.
- **Analytics** would split between the two variants if any tracking were ever added (currently none).
- **Sharing** is inconsistent — some people copy with `www`, some without.

For a small marketing site with low SEO ambition, the impact is minor. For a site investing in search visibility, it's worth fixing.

### The plan

A Cloudflare Redirect Rule, configurable in ~30 seconds in the dashboard:

1. **Cloudflare dashboard → `ezziclarity.ca` → Rules → Redirect Rules → Create rule.**
2. **Rule name:** `Redirect www to apex`.
3. **`When incoming requests match`:**
   - Field: **Hostname**
   - Operator: **equals**
   - Value: `www.ezziclarity.ca`
4. **`Then`:**
   - Type: **Static**
   - URL: `https://ezziclarity.ca`
   - Preserve query string: **ON**
   - Preserve path suffix: **ON**
   - Status code: **301**
5. **Deploy.**

### What it does

After the rule deploys, hitting `https://www.ezziclarity.ca/services` will return `HTTP 301` with `Location: https://ezziclarity.ca/services`. The browser silently follows. The user sees the apex URL in the address bar; analytics and SEO see one canonical hostname.

### Verification

```bash
curl -sIL https://www.ezziclarity.ca/services
# Should show: HTTP/2 301 with location: https://ezziclarity.ca/services
# Followed by: HTTP/2 200 from ezziclarity.ca
```

The apex URL itself should continue returning 200 directly with no redirect:

```bash
curl -sI https://ezziclarity.ca/services
# Should show: HTTP/2 200
```

### Alternatives considered

- **Redirect apex to www** (the older convention) — rejected. Most modern best practice uses the bare apex as canonical; subdomains are reserved for specific subsystems (`docs.`, `api.`, `blog.`).
- **Leave both serving the same content** — the current state. Works, but not ideal long-term.

---

## 3. Arabic native-speaker review

The 2026-06-08 two-pillar restructure added new copy across the Arabic pages — the Consulting rename, the new Books pillar, reframed home sections, and updated navigation. These strings were translated as part of the restructure but have **not yet been reviewed by a native Arabic speaker**.

A checklist lives in the repo at [`docs/superpowers/specs/arabic-review-checklist.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/docs/superpowers/specs/arabic-review-checklist.md). The review covers: natural phrasing (not just literal translation), RTL layout and punctuation, appropriate register, and whether the "transition and belonging" emotional tone carries through in Arabic.

No deploy blocker for static content, but worth completing before any active promotion of the AR pages.

---

## 4. Design follow-ups (post Soft Modern redesign, 2026-06-11)

Deferred consciously during the Soft Modern redesign (spec: `docs/superpowers/specs/2026-06-11-soft-modern-redesign-design.md`). These are polish items, not functional gaps:

- **Founder portrait opt-in.** The About pages' `.founder-frame` ships as a gradient placeholder. `assets/images/arva-portrait.png` already exists in the repo; dropping it in is a one-line edit per language (an `<img>` inside the frame — `.founder-frame img` styling is already in place). Waiting on Vijay's call.
- **Books cover art slots.** The Books pages' "Coming soon / In development" cards are designed to take real cover images (`.service-card-img` + tint-overlay pattern) without redesign, once artwork exists.
- **Resources reveal stagger.** The design spec mentioned a gentle stagger on the nine resources cards; reveals currently fire per section container. A small `transition-delay` ladder would close it. Cosmetic.
- **Real-device visual pass.** The redesign was verified by automated sweep + desktop browser; a quick pass on a real phone/tablet (especially the AR pages) would be good diligence.

---

## How items get added or moved off this roadmap

When something new comes up that's not urgent — a known issue, a deferred polish, an idea for future — drop it into the canonical [`ROADMAP.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/ROADMAP.md) in the repo. When you finish an item, move its description from `ROADMAP.md` to a dated entry in [`CHANGELOG.md`](https://github.com/vijaybpanangi/ezziclarity/blob/main/CHANGELOG.md).

Then update this Wiki page if you want the long-form narrative version to stay in sync, or let it drift — the Wiki is the *story*, the repo files are the *record*.
