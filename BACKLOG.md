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

## Future

### Image Optimization
**Status:** Future | **Priority:** Medium

Headshot is 955KB JPG — convert to WebP with JPG fallback, target <250KB. OG image is 308KB at 2400x1260 — resize to 1200x630, target ~80KB. Consider responsive `srcset` for headshot.

### Grain Texture Performance
**Status:** Future | **Priority:** Low

The `body::before` paper grain uses an inline SVG `feTurbulence` filter with `mix-blend-mode: multiply`. Computationally expensive on mobile for a barely-visible effect (0.03 opacity). Consider replacing with a static noise PNG or removing.

### Squarespace Rebuild
**Status:** Future | **Priority:** Medium

Scrape Beerock portfolio from Squarespace (content, images, assets), rebuild as a static HTML/CSS site, and host on Vercel under `beerock.com`. Goal: stop paying for Squarespace.

### OG Image Contrast
**Status:** Resolved | **Priority:** Low

Previously the terracotta tagline was hard to read at thumbnail size. OG image was regenerated with v4 design (Newsreader typography, brass accent rule) — contrast is improved.
