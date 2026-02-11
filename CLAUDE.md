# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BrockBusby.com is a credibility site for Brock Busby's fractional product leadership practice. It supports warm leads — visitors arrive after a conversation and are validating their gut feeling, not discovering Brock for the first time. The target audience is Series A-D founders/executives who need product leadership without full-time overhead.

**Live URL**: https://brockbusby.com
**GitHub**: https://github.com/beerock/fractional

## Design Principles

- Loads instantly (no JS framework overhead)
- Reads in under 60 seconds
- Single clear CTA (Book a Call via Calendly)
- Feels like talking to a real person — not a template or AI-generated
- **Aesthetic: Warm Editorial** — cool calm foundation with warm human energy on top. Authority without coldness, warmth without being soft.

## Architecture

Static HTML/CSS site with no build step or dependencies:

- **index.html** — Single-page document with sections: nav, hero, client logos, "Where I Help", "Why Me" proof points, CTA, and footer
- **styles.css** — All styling, including CSS custom properties design system, responsive breakpoints, and component styles
- **Calendly**: CTA buttons link to `https://calendly.com/brockbusby/30min`
- **Google Fonts**: Source Serif 4 and Work Sans via preconnect + stylesheet link

To develop, open `index.html` in a browser or use any static file server.

## Project Structure

```
index.html          → Single-page document (all content)
styles.css          → All styling, design system, responsive breakpoints
images/             → Headshot, OG image (og-image.png), apple touch icon
favicon.svg         → SVG favicon
favicon.ico         → ICO fallback
BACKLOG.md          → Feature/task backlog (not in CLAUDE.md)
DNS-MIGRATION.md    → DNS migration checklist (completed)
.claude/            → Claude Code hooks and agents
```

## Design System (styles.css)

- **Colors**: Warm editorial palette as CSS variables (`--bg: #FAF9F7` warm cream, `--text: #2C2420` dark brown, `--accent: #B86B4A` terracotta, `--muted: #9A8B80` warm gray)
- **Typography**: Source Serif 4 (serif, display/headlines), Work Sans (sans-serif, body), loaded from Google Fonts
- **Wordmark**: "Brock" + "Busby" both Source Serif 4 weight 500 via `.wordmark-first` / `.wordmark-last`
- **Hero**: Asymmetric — headshot overlaps into logos section on desktop (transform: translateY(40px)), disabled on tablet/mobile
- **Footer**: Tiered hierarchy — Beerock link (opacity 0.8), copyright (opacity 0.65, smaller)
- **OG image**: Left-aligned editorial layout (og-image.png), terracotta tagline readable but could be improved
- **Fluid sizing**: `clamp()` for responsive typography
- **Layout**: Max-width 900px, CSS Grid for hero and proof-grid, Flexbox for nav and problem statements
- **Breakpoints**: 1024px (desktop), 768px (tablet/mobile transition)
- **Transitions**: Consistent 0.2s ease on interactive elements

## Deployment

Hosted on Vercel with automatic deploys from `main` branch on GitHub. No build command needed — Vercel serves static files directly.

## Domain Architecture

- **brockbusby.com** → This site (Vercel). DNS managed in Cloudflare.
- **beerock.com** → Beerock product portfolio (Squarespace, will migrate to Vercel later)
- **brock@brockbusby.com** → Email via Google Workspace (alias domain on beerock.com workspace)
- Footer links to beerock.com for portfolio — this is intentional, not circular

## Git Worktree Safety

**At the start of every session**, before making any file changes:

1. Check current branch: `git branch --show-current`
2. **If on `main`:** Stop and alert the user. Suggest creating a worktree or feature branch based on the task.
3. **If on a feature branch:** Confirm with user — continue on current branch or switch?
4. Once confirmed, proceed for the rest of the session without re-prompting.

**Worktree paths:** `../fractional-worktrees/<branch-name>`

See global `~/.claude/CLAUDE.md` for full worktree workflow conventions (creation, setup, cleanup).

## Critical Gotchas

- **No package.json**: This is not a Node project. No `npm install`, no build step.
- **No JavaScript**: Adding JS breaks a core design principle. Only add if user explicitly requests it.
- **CSS variables only**: Never use hardcoded hex colors — always reference `--bg`, `--text`, `--accent`, `--muted`.
- **Vercel deploys from `main`**: Anything merged to `main` goes live immediately.
- **SVG favicon**: Can't load Google Fonts — uses Georgia fallback. Weight differences imperceptible at 32x32.

## Always Do

- Track backlog items in [BACKLOG.md](BACKLOG.md) — never in CLAUDE.md
- Use CSS custom properties (`--bg`, `--text`, `--accent`, `--muted`) for all colors
- Test changes at desktop (1024px+), tablet (768px), and mobile (<768px)
- Use `clamp()` for new font sizes to maintain fluid typography
- Keep external links with `target="_blank" rel="noopener"`
- Check continuation prompt context before asking user questions about design direction

## Never Do

- Use hardcoded color values — always use CSS variables
- Add JavaScript unless explicitly requested (performance is a design principle)
- Use inline styles — all styling goes in `styles.css`
- Add framework dependencies (React, Tailwind, etc.) — this is intentionally plain HTML/CSS

## Quick Reference

### Dev Commands
```bash
# No build step — open index.html directly or use any static server:
npx serve .                    # Quick local server
python -m http.server 8000     # Alternative
```
