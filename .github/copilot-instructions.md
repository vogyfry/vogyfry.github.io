---
applyTo: "**"
---

# Vogyfry GitHub Pages — Copilot Instructions

## Architecture

This repo (`vogyfry.github.io`) is the whole of **pravalabs.app**: the company home page and
every product's pages. It is the only source. No app repo has a `website/` folder or a workflow
that publishes into this repo any more (Mavee, TradeSocial and Pravida were moved here on
2026-12-08), so every page is edited here and nowhere else.

- GitHub Pages, legacy build from `main` at `/`; `.nojekyll`; `CNAME` (`pravalabs.app`) at the
  repo root. No build step: what is in `main` is the site. A push to `main` deploys in about 30 s.
- One folder per product, named by its brand id: `tradesocial/`, `toolport/`, `boatnavi/`,
  `pravida/`, `echobridge/`, `mavee/`, `printrelay/`, `screenshare/`, `capsulestudio/`. Each
  holds `index.html`, `privacy.html`, `support.html`, the terms page where there is one,
  `styles.css` and `images/`.
- Cloudflare sits in front: HTML is cached for 10 minutes, CSS and images for 4 hours, so bump
  `?v=YYYYMMDD` on every reference when a stylesheet or image changes.

## Important Rules

- **Edit product pages only here.** Do not add a `website/` folder or a sync workflow to an app
  repo; that is how pages used to be overwritten by stale copies.
- **Never put app source code in this repo**: it is public. App repos stay private.
- **HTTPS is enforced in Cloudflare** (Always Use HTTPS, since 2026-11-13), not in GitHub Pages:
  GitHub's `https_enforced` cannot be turned on behind Cloudflare's proxy. Check with
  `curl -sI http://pravalabs.app/` (expect a 301 to https). Write every link as https.

## Product Page Footer Standard

Every product folder on pravalabs.app (`tradesocial/`, `toolport/`, `boatnavi/`, `pravida/`,
`echobridge/`, `mavee/`, `printrelay/`, `screenshare/`, `capsulestudio/`) follows these rules. The footer CSS is identical in
every product's `styles.css`; keep it that way.

1. **One footer per product, identical on every page in its folder:** index, privacy,
   support, terms, and any other page (Toolport's download and thanks). No separate short
   footer on subpages.
2. **Three columns in `.footer-grid`, exactly.** The grid is `2fr 1fr 1fr`; a fourth child
   wraps to a new row. No "Product" column of `#anchor` links: the top nav already has them,
   and anchors break on subpages.
   - **Brand:** `<div class="footer-brand"><img src="images/favicon.png" alt=""><span>Name</span></div>`
     then one `.footer-description` sentence that ends "By Prava Labs." The name is the one
     the page's `<title>` uses ("Prava PrintRelay", "Prava Toolport", "BoatNavi", ...).
   - **Help** (`<h4>Help</h4>`): Support, Privacy Policy, the terms page, support@pravalabs.app.
     The terms label matches that page's own title: "Terms of Service", except PrintRelay's
     "Terms of Use" (the app and App Store link to it as "Terms of Use (EULA)", guideline 3.1.2).
     Leave the terms link out only when the product has no terms page (BoatNavi and Capsule Studio, for now).
   - **Prava Labs** (`<h4>Prava Labs</h4>`): All Products (`/`), then every other public
     product in home-page order (TradeSocial, Toolport, BoatNavi, Pravida, EchoBridge, Mavee,
     PrintRelay, ScreenShare, Capsule Studio), short names, leaving out the current product. Adding or removing a product
     means updating this column on every product's pages.
3. **Links are `<ul class="footer-links"><li><a>`** — bare `<a>` tags run together on one line.
4. **Bottom line:** `&copy; 2026 Prava Labs, LLC &nbsp;&middot;&nbsp; Made in California`.
   No repeated links, no "All rights reserved.", `·` separators only.
5. **Optional notice** — `<p class="footer-notice">` inside `.footer-bottom`, above the
   copyright, only for a required disclosure: TradeSocial "All trading is simulated.",
   Toolport's Stripe payment line and 14-day money-back guarantee.
6. **No inline styles** in footers. Add a class to `styles.css`, in all seven copies.
7. **Title Case** for footer labels and headings (Privacy Policy, Terms of Service, All Products).

The company home page (`/index.html`) has its own footer and is not covered by these rules.
