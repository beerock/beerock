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

## Future

### Logo Bar — Real Company Logos
**Status:** Future | **Priority:** High

Replace the current text-only company names in the logo bar with actual logos. Companies: Nike, American Express, HBO, Bungie, Wizards of the Coast, and any others currently listed. Source official SVG/PNG logos, optimize for the linen background, size and align consistently. Consider dark/light variants for legibility on `--bg-alt`.



### Grain Texture Performance
**Status:** Future | **Priority:** Low

The `body::before` paper grain uses an inline SVG `feTurbulence` filter with `mix-blend-mode: multiply`. Computationally expensive on mobile for a barely-visible effect (0.03 opacity). Consider replacing with a static noise PNG or removing.

### Squarespace Rebuild
**Status:** Future | **Priority:** Medium

Scrape Beerock portfolio from Squarespace (content, images, assets), rebuild as a static HTML/CSS site, and host on Vercel under `beerock.com`. Goal: stop paying for Squarespace.
