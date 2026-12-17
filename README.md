# JWON Company — official website

Static site for **JWON Company**, publisher of AccountQuote for WooCommerce.

- Live: https://vmthis0307-boop.github.io/jwon-company/
- Pages: `index.html` (company home, 5-language switcher), `accountquote.html` (AccountQuote product page, same 5-language switcher), `guides.html` (English SEO/AEO hub: three guides, three comparisons, FAQ with `TechArticle` + `FAQPage` JSON-LD)
- Languages: English, 한국어, 日本語, Español, Deutsch — detected from the browser, switchable with the header 🌐 selector, and remembered in `localStorage` (`jwon-lang`); `?lang=ko` (and so on) forces one for a link.
- Built with plain HTML and CSS (no build step).
- Images: the pages load small WebP derivatives (`assets/jwon-logo-128.webp`, `assets/accountquote-icon-256.webp`) through `<picture>` with a PNG fallback of the same size; the full-size PNGs (`jwon-logo.png`, `accountquote-icon.png`) stay for JSON-LD and the brand kit. Social sharing uses `assets/og-banner-1200x630.png` (1200×630, 1.91:1) on all three pages; it is built from `assets/hero-banner.png` (1536×1024, kept unchanged). Regenerate the derivatives with `python3 tools/make_site_image_derivatives.py` when an original changes.
- Hosted on GitHub Pages from the `main` branch root (`.nojekyll` disables Jekyll processing).

## Editing

Edit `index.html`, `accountquote.html` or `guides.html` directly and push to `main`; the live page updates within about a minute. Both pages carry their copy in an inline `I18N` dictionary (one block per language, same keys), so a wording change has to be made in all five languages and in the markup default (English) together — `tools/validate_product_page.py` and `tools/validate_site.py` fail when they drift apart.

## Status notes

- Pricing, free-core download, and checkout buttons are intentionally non-linked pre-launch labels until the WordPress.org listing and the paid checkout are live.
- Pro prices ($49/yr 1 site, $99/yr 5 sites, excl. VAT) are planned pre-launch pricing, not a live offer. They become final only once the Freemius store is set up and checkout is approved; sale starts from that point. Refund terms will be shown at Freemius checkout after the store opens. The renewal rate follows the Freemius checkout terms once the store is live — the planned price is not locked in for later renewals.
- Support: Free Core — WordPress.org support forum once the plugin is approved there; Pro — email support. This repository's Issues are not a support channel.
- The "Market Comparison" table reflects public 1-site annual list prices as of December 2026; re-check before updating.
