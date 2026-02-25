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
- **cal.com**: CTA buttons link to `https://cal.com/brockbusby`
- **Google Fonts**: Newsreader (display serif) and DM Sans (body sans-serif) via preconnect + stylesheet link

To develop, open `index.html` in a browser or use any static file server.

## Project Structure

```
index.html          → Single-page document (all content)
styles.css          → All styling, design system, responsive breakpoints
images/             → Headshot, OG image (og-image.png), apple touch icon
favicon.svg         → SVG favicon
favicon.ico         → ICO fallback
BACKLOG.md          → Feature/task backlog (not in CLAUDE.md)
.claude/            → Claude Code hooks and agents
```

### Claude Code Customizations
- **`/audit`**, **`/doc-sync`**, **`/ship`** — global skills in `~/.claude/skills/`
- Skills are prompt templates (SKILL.md files), not callable functions
- **PostToolUse hook**: Warns on Edit/Write when on `main` branch

## Design System (styles.css)

- **Colors**: CSS variables (`--bg: #F5F1EA` warm linen, `--bg-alt: #EBE6DC` darker linen, `--bg-dark: #181715` near-black, `--text: #1A1816` dark brown, `--accent: #9B7B4D` antique brass, `--muted: #8B847D` warm gray)
- **Typography**: Newsreader (display serif, headlines/stats/quotes), DM Sans (body sans-serif), loaded from Google Fonts
- **Wordmark**: "Brock Busby" in Newsreader italic 300 weight via `.wordmark`
- **Hero**: Centered headline with brass em-dash, horizontal rule divider, body paragraph below
- **Brass accents**: Consistent editorial rhythm — hero rule, help card border markers (::before), section heading rules (::before on `.section-heading`), pull-quote decorations, CTA button, credential stats, drop-cap quotes (::first-letter on `.help-quote`)
- **Help cards**: Italic serif quotes with brass drop-cap `::first-letter` (1.3em), brass accent markers on top border via `::before`
- **Logo bar**: "Select clients" label above company names, bg-alt background (no borders — bg color change handles separation)
- **Quote sections**: Bungie quote uses brass horizontal rule (`.pull-quote::before`), Dominic quote uses decorative brass quotation mark (`.quote-divider--testimonial`)
- **Footer**: Links stacked on mobile (Let's Talk → email → LinkedIn), horizontal row on tablet+. Beerock.com in copyright line. Easter egg + copyright below.
- **OG image**: Left-aligned editorial layout (og-image.png), optimized for thumbnail legibility — non-italic tagline, 24px subtitle. Kept as PNG for social crawler compatibility.
- **Headshot**: WebP (127KB) with JPG fallback via `<picture>` element. Resized to 880x880 (2x retina).
- **Credentials section**: Stats as flex column (never side-by-side), Nike stat uses `--growth` flex layout with arrow, proof groups with editorial labels ("Industry honors", "Press"), centered on mobile
- **Fluid sizing**: `clamp()` for responsive typography
- **Layout**: Max-width 840px, Flexbox-based layout throughout
- **Breakpoints**: 1024px (desktop), 768px (tablet/mobile transition)
- **Transitions**: Consistent 0.2s ease on interactive elements

## Deployment

Hosted on Vercel with automatic deploys from `main` branch on GitHub. No build command needed — Vercel serves static files directly.

## Git Worktree Safety

**At the start of EVERY new session**, before making any file changes:

1. **Detect environment** using `git worktree list` and `git branch --show-current`
2. **If on `main`:** STOP, alert user, suggest worktree or branch
3. **If on a feature branch:** Confirm and proceed
4. **Once confirmed:** No further prompting needed

**Worktree paths:** `../fractional-worktrees/<branch-name>`

See `~/.claude/CLAUDE.md` for full worktree conventions (auto-setup, cleanup, mid-session migration).

## Critical Gotchas

- **No package.json**: This is not a Node project. No `npm install`, no build step.
- **Minimal JavaScript**: Inline scroll-reveal script (IntersectionObserver, respects `prefers-reduced-motion`) is the only JS. No frameworks, no external scripts.
- **Vercel deploys from `main`**: Anything merged to `main` goes live immediately.
- **SVG favicon**: Brass background (#9B7B4D) + white "B" in Newsreader/Georgia. Can't load Google Fonts in SVG — uses Georgia fallback.
- **OG images must be PNG**: Social crawlers (iMessage, Twitter, Facebook) don't reliably support WebP.
- **Chrome path on this machine**: `"/c/Program Files (x86)/Google/Chrome/Application/chrome.exe"` — used for headless screenshots.

## Always Do

- Track backlog items in [BACKLOG.md](BACKLOG.md) — never in CLAUDE.md
- Test changes at desktop (1024px+), tablet (768px), and mobile (<768px)
- Use `clamp()` for new font sizes to maintain fluid typography
- Keep external links with `target="_blank" rel="noopener"`
- Check continuation prompt context before asking user questions about design direction

## Never Do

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
```

### Image Tools
```bash
# WebP conversion + resize (headshot)
npx --yes sharp-cli -i <input> -o <output> -f webp -q 88 resize 880 880

# OG image screenshot (1200x630)
"/c/Program Files (x86)/Google/Chrome/Application/chrome.exe" --headless=new "--screenshot=<absolute-path>.png" --window-size=1200,630 --disable-gpu --hide-scrollbars "file:///<absolute-path>.html"
```

*Last Updated: February 25, 2026*
