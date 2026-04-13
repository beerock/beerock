# CLAUDE.md

## Project Overview

BrockBusby.com is a credibility site for Brock Busby's fractional product leadership practice. It supports warm leads — visitors arrive after a conversation and are validating their gut feeling, not discovering Brock for the first time. The target audience is Series A-D founders/executives who need product leadership without full-time overhead.

**Live URL**: https://brockbusby.com
**GitHub**: https://github.com/beerock/fractional

## Design Principles

- Loads instantly (no JS framework overhead)
- Reads in under 60 seconds
- Single clear CTA (Book a Call via cal.com)
- Feels like talking to a real person — not a template or AI-generated
- **Aesthetic: Warm Editorial** — cool calm foundation with warm human energy on top. Authority without coldness, warmth without being soft.

## Architecture

Static HTML/CSS site with no build step or dependencies:

- **index.html** — Single-page document with 11 sections: header, hero, how-I-help cards, logo bar, origin story, Bungie quote, team, Dominic quote, CTA, credentials, footer
- **styles.css** — All styling, including CSS custom properties design system, responsive breakpoints, and component styles
- **cal.com**: CTA buttons link to `https://cal.com/brockbusby` with UTM params (`utm_content` differentiates header/midpage/footer clicks)
- **Google Fonts**: Newsreader (display serif) and DM Sans (body sans-serif) via preconnect + stylesheet link

To develop, open `index.html` in a browser or use any static file server.

## Project Structure

```
index.html          → Single-page document (all content)
styles.css          → All styling, design system, responsive breakpoints
vercel.json         → Security headers + cache headers for static assets
robots.txt          → Crawler rules, points to sitemap
sitemap.xml         → Single-URL sitemap (update lastmod only when page *content* changes — not for SEO/metadata/code fixes)
images/             → Headshot, OG image (og-image.png), apple touch icon
favicon.svg         → SVG favicon
favicon.ico         → ICO fallback
BACKLOG.md          → Feature/task backlog (not in CLAUDE.md)
.claude/            → Claude Code hooks and agents
```

### Claude Code Customizations
- **`/audit`**, **`/doc-sync`**, **`/ship`** — global skills in `~/.claude/skills/`
- **`/brock-personal-brand`** — global skill for copy review. Use when writing or evaluating any site copy to verify voice authenticity (no corporate speak, no AI patterns, "beer with a friend" energy).
- Skills are prompt templates (SKILL.md files), not callable functions
- **PostToolUse hook**: Warns on Edit/Write when on `main` branch

## Design System (styles.css)

- **Colors**: CSS variables (`--bg: #F5F1EA` warm linen, `--bg-alt: #EBE6DC` darker linen, `--bg-dark: #181715` near-black, `--text: #1A1816` dark brown, `--accent: #9B7B4D` antique brass, `--muted: #8B847D` warm gray, `--white: #ffffff` for text-on-accent/selection)
- **Typography**: Newsreader (display serif, headlines/stats/quotes), DM Sans (body sans-serif), loaded from Google Fonts
- **Brass accents**: Consistent editorial rhythm throughout — preserve this pattern when adding new elements
- **Section backgrounds alternate**: linen → bg-alt → linen → bg-alt → dark → bg-alt → linen. No borders between sections — background changes handle separation.
- **Narrative section rhythm**: Heading + one dense paragraph (3-5 sentences). Origin story, team, and hero all follow this pattern. Don't split into multiple short paragraphs — it breaks visual consistency.
- **Quote sections are visually differentiated**: Bungie quote ≠ Dominic quote. Don't make them identical.
- **Images**: Headshot uses `<picture>` with WebP + JPG fallback. OG image is PNG (social crawlers need PNG).
- **Layout**: Max-width 840px, Flexbox, `clamp()` for fluid typography
- **Breakpoints**: 1024px (desktop), 768px (tablet/mobile transition)

## Deployment

Hosted on Vercel with automatic deploys from `main` branch on GitHub. No build command needed — Vercel serves static files directly.

- **Vercel domains**: apex `brockbusby.com` = Production, `www.brockbusby.com` = 308 permanent redirect to apex. Matches the canonical `<link>` and consolidates SEO/analytics on one hostname. Don't promote www to production.
- **`fractional.vercel.app`**: Auto-generated per project; not assigned as a domain and doesn't need to be. Preview deployments still get their own `*.vercel.app` URLs.
- **Analytics**: Vercel Web Analytics (script tags in `<head>`, free tier — 50k events/month and 30 days retention, shared across all projects in the workspace). Served from the site's own origin (`/_vercel/insights/script.js`) so it's first-party and less likely to be blocked by privacy browsers than a third-party beacon.
- **UTM tracking**: CTA links include UTM params; booking source visible in cal.com booking details
- **Security headers**: Configured in `vercel.json` (X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, X-DNS-Prefetch-Control)
- **Cache headers**: `vercel.json` — `styles.css` at 1 week, favicons at 1day, images at 1yr immutable
- **SEO**: `robots.txt` + `sitemap.xml` at root, canonical URL + JSON-LD structured data in `<head>`
- **Google Search Console**: Verified via Cloudflare DNS TXT record (domain property). Submit sitemap via full URL (`https://brockbusby.com/sitemap.xml`) — GSC requires the full URL, not just the filename.

## Git Worktree Safety

**At the start of EVERY new session**, before making any file changes:

1. **Detect environment** using `git worktree list` and `git branch --show-current`
2. **If on `main`:** STOP, alert user, suggest worktree or branch
3. **If on a feature branch:** Confirm and proceed
4. **Once confirmed:** No further prompting needed

**Worktree paths:** `../fractional-worktrees/<branch-name>`

See `~/.claude/CLAUDE.md` for full worktree conventions (auto-setup, cleanup, mid-session migration).

## Critical Gotchas

- **Headline = 5 things to update**: When the hero headline changes, sync: `<meta name="description">`, `<meta property="og:description">`, `<meta name="twitter:description">`, the JSON-LD `description`, and **regenerate `images/og-image.png`** (it's a static PNG — social previews won't update otherwise).
- **No package.json**: This is not a Node project. No `npm install`, no build step.
- **Minimal JavaScript**: Inline scroll-reveal script + Vercel Web Analytics script tags. No frameworks, no bundled scripts. Adding new JS requires explicit request.
- **Vercel deploys from `main`**: Anything merged to `main` goes live immediately.
- **SVG favicon**: Brass background (#9B7B4D) + white "B" in Newsreader/Georgia. Can't load Google Fonts in SVG — uses Georgia fallback.
- **OG images must be PNG**: Social crawlers (iMessage, Twitter, Facebook) don't reliably support WebP.
- **vercel.json**: Contains security headers. Don't remove or restructure without checking header implications.
- **Cloudflare is DNS-only (gray cloud)**: Proxy is intentionally OFF — Vercel handles CDN, SSL, and DDoS. Enabling Cloudflare proxy breaks Vercel Analytics (IP masking) and complicates SSL. Do not suggest enabling it.
- **`immutable` cache only for content-hashed files**: `images/*` use immutable (filenames include dates). `styles.css` and favicons use shorter TTLs — they have no cache-busting mechanism.
- **`data-reveal` opacity: 0 is intentional**: Sections start invisible for the scroll-reveal animation. Not a bug.
- **Press links may redirect**: Don't flag working redirects as broken. The `gamesbeat.com` press link is correct — VentureBeat content moved there post-spinoff.
- **JSON-LD Rich Results warnings**: `telephone`, `priceRange`, and `address` are flagged as optional missing fields — all N/A for a remote fractional consultant. Ignore them.

## Always Do

- Track backlog items in [BACKLOG.md](BACKLOG.md) — never in CLAUDE.md
- Test changes at desktop (1024px+), tablet (768px), and mobile (<768px)
- Use `clamp()` for new font sizes to maintain fluid typography
- Keep external links with `target="_blank" rel="noopener"`
- Read prior conversation context before asking design direction questions — the user may have already stated preferences
- Preserve UTM params on cal.com CTA links when editing — they track booking attribution

## Never Do

- Write em-dashes (`&mdash;`) in body copy — they read as AI-generated. Use periods, commas, or sentence restructuring instead. (Exception: OG/Twitter title separators like `"Brock Busby &mdash; Role"` are standard convention and fine.)
- Use hardcoded color values — always use CSS variables (exception: `rgba()` opacity variants of base colors are acceptable)
- Add JavaScript beyond the existing scroll-reveal script without explicit request
- Use inline styles — all styling goes in `styles.css`
- Add framework dependencies (React, Tailwind, etc.) — this is intentionally plain HTML/CSS

## Quick Reference

### Dev Commands
```bash
# No build step — open index.html directly or use any static server:
npx serve .                    # Quick local server
python -m http.server 8000     # Alternative
# Regenerate OG image (template deleted after use — restore from git first):
git show 32c8b8c:og-template.html > og-template.html
# Edit og-template.html copy, then screenshot and delete:
"/c/Program Files (x86)/Google/Chrome/Application/chrome.exe" --headless=new --screenshot="$(pwd)/images/og-image.png" --window-size=1200,630 "file:///$(pwd)/og-template.html"
rm og-template.html
# Verify Vercel security headers:
curl -sI https://brockbusby.com | grep -iE "(x-frame|x-content|referrer|permissions)"
# Validate live SEO/cache setup:
curl -s https://brockbusby.com/robots.txt
curl -s https://brockbusby.com/sitemap.xml
curl -sI https://brockbusby.com/styles.css | grep -i cache-control
curl -s https://brockbusby.com | grep -E "(canonical|ld\+json)"
```

---

*Last Updated: April 10, 2026 (reverted from Cloudflare Web Analytics back to Vercel Web Analytics — Vercel free tier supports multi-project use at 50k events/month, and first-party loading captures more data from privacy-aware visitors)*
