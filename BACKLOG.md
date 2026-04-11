# Backlog

## Completed

### DNS Migration
**Status:** Complete | **Priority:** High

Migrated fractional site from beerock.com → brockbusby.com. Set up Cloudflare DNS, Google Workspace email (brock@brockbusby.com), Vercel hosting. Moved beerock.com to point to Squarespace portfolio. Renamed GitHub repo to beerock/fractional.

### brockbusby.com Rebrand
**Status:** Complete | **Priority:** High

Updated all content from Beerock → Brock Busby. New client logos (American Express, HBO), AI proof point, meta tags, OG image, footer hierarchy. Migrated fonts from Fraunces → Source Serif 4. Added hero overlap and tiered footer.

### Site Redesign v4 — "Type Forward + Warmth"
**Status:** Complete | **Priority:** High

Full ground-up redesign: Newsreader + DM Sans typography, linen/brass palette, 11-section editorial layout, scroll reveal animations, credentials section with proof labels, footer restructure (stacked mobile, Beerock.com in copyright), mobile-optimized header (controlled subtitle wrap), hero-to-cards spacing tuned. OG image and favicon updated to match.

### Editorial Polish & Image Optimization
**Status:** Complete | **Priority:** Medium

Mobile spacing improvements (content sections 48→56px, hero-to-cards gap widened). Editorial brass accents: help card border markers, section heading rules, drop-cap quotes (::first-letter), logo bar "Select clients" label, differentiated quote sections (Bungie=brass rule, Dominic=brass quotation mark). Removed redundant logo bar borders. Headshot optimized: 978KB JPG → 127KB WebP with JPG `<picture>` fallback. OG image redesigned for thumbnail legibility (larger text, non-italic tagline, 315KB → 200KB). Vignette and CTA transition effects tried and rejected — hard cut kept as intentional editorial contrast.

### Analytics & Tracking Setup
**Status:** Complete | **Priority:** Medium

Added Vercel Web Analytics (lightweight script tags, no npm/React). CTA links updated with UTM params (utm_source, utm_medium, utm_campaign, utm_content) to track header/midpage/footer click attribution in cal.com booking details. Security headers added via vercel.json (X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, X-DNS-Prefetch-Control). Cal.com brand color set to brass (#9B7B4D).

### Post-Launch Infrastructure & SEO
**Status:** Complete | **Priority:** High

Cloudflare DNS review (confirmed gray cloud/DNS-only, correct for Vercel). DNSSEC enabled. Google Search Console verified via DNS TXT record. Added `robots.txt`, `sitemap.xml`, canonical URL, and JSON-LD structured data (Person + ProfessionalService schema). Cache headers added to `vercel.json` for static assets. Audit fixes: VentureBeat press link corrected (`gamesbeat.com` → `venturebeat.com`), LinkedIn URLs updated to `www.linkedin.com`, Newsreader 600 weight removed from Google Fonts URL, `--white` CSS token added, `immutable` cache removed from `styles.css` and favicons.

## Future

### Logo Bar — Real Company Logos
**Status:** Future | **Priority:** High

Replace the current text-only company names in the logo bar with actual logos. Companies: Nike, American Express, HBO, Bungie, Wizards of the Coast, and any others currently listed. Source official SVG/PNG logos, optimize for the linen background, size and align consistently. Consider dark/light variants for legibility on `--bg-alt`.



### Scroll Reveal — IntersectionObserver Fallback
**Status:** Complete | **Priority:** Medium

Added guard: if `IntersectionObserver` is unavailable, immediately adds `is-visible` to all `[data-reveal]` elements so sections aren't permanently hidden.

### Headshot `<source>` Missing `sizes` Attribute
**Status:** Future | **Priority:** Medium

The `<picture>` element's `<source>` tag has no `sizes` attribute, so mobile browsers download the full 880x880 WebP for a ~280px display slot. Add `sizes="(min-width: 1024px) 260px, 280px"` to the `<source>` tag. Also fix `width`/`height` on the `<img>` to match the actual source dimensions (880x880 instead of 440x440).

### CSS — Fluid Typography Gaps
**Status:** Future | **Priority:** Low

Two elements use hard pixel sizes instead of `clamp()`, inconsistent with the rest of the design system: (1) Testimonial quote mark pseudo-element at `font-size: 56px` (`styles.css:497`) — use `clamp(40px, 8vw, 56px)`. (2) `.wordmark` uses three hard breakpoint overrides (28px/34px/40px) instead of a single `clamp(28px, 4vw, 40px)`.

### CSS — Minor Cleanup
**Status:** Partial | **Priority:** Low

(1) Dead rule `help-card:last-child { border-bottom: none }` — removed. (2) `.btn-primary { transition: all }` — scoped to specific properties. (3) `.btn-primary:focus-visible` missing `border-radius: 4px` to match button shape — still to do.

### Grain Texture Performance
**Status:** Future | **Priority:** Low

The `body::before` paper grain uses an inline SVG `feTurbulence` filter with `mix-blend-mode: multiply`. Computationally expensive on mobile for a barely-visible effect (0.03 opacity). Consider replacing with a static noise PNG or removing.

### Google Fonts — Non-Blocking Load
**Status:** Future | **Priority:** Medium

Google Fonts CSS is loaded synchronously, causing FOUT (flash of unstyled text) on first visit. Fix: use `media="print" onload="this.media='all'"` pattern or self-host fonts via Vercel CDN. Self-hosting eliminates the external request entirely and works well with Vercel's CDN + immutable cache.

### Accessibility — Help Card Blockquote Semantics
**Status:** Future | **Priority:** Medium

`.help-quote` elements use `<blockquote>` but the content is fictional customer voice, not external quotations. Semantically should be `<p class="help-quote">` or `<q>`. Requires verifying CSS selectors are class-based (not element-based) before changing HTML element.

### Accessibility — Keyboard & Screen Reader Improvements
**Status:** Future | **Priority:** Low

Batch of minor a11y fixes: (1) `aria-label="... - opens in new tab"` on the three CTA links with `target="_blank"`. (2) `aria-hidden="true"` on footer separator `<span class="sep">` dots. (3) Wrap logo bar company names in `<ul>/<li>` with `aria-label="Clients I've worked with"`. (4) `<cite>` element used for person attribution — spec says it should be for work titles, not names. (5) `<article>` on help cards is semantically incorrect for tightly-coupled pitch content — use `<div>`.

### JPG Fallback — Resize to 560px
**Status:** Future | **Priority:** Low

The headshot JPG fallback (`brock-busby-headshot-march-2025.jpg`) is 978KB at 880x880px but displays at max 280px. Regenerate at 560px width (~100-150KB). WebP primary is fine at 127KB.

### Security — Content-Security-Policy Header
**Status:** Future | **Priority:** Low

No CSP header is set in `vercel.json`. A baseline CSP would restrict font/script loading to known origins. Requires careful configuration to not break Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`), Cloudflare Web Analytics (`static.cloudflareinsights.com` + `cloudflareinsights.com`), and cal.com links. The inline scroll-reveal script requires `'unsafe-inline'` or nonce.

### Squarespace Rebuild
**Status:** Future | **Priority:** Medium

Scrape Beerock portfolio from Squarespace (content, images, assets), rebuild as a static HTML/CSS site, and host on Vercel under `beerock.com`. Goal: stop paying for Squarespace.
