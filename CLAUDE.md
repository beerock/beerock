# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Beerock is a credibility site for Brock Busby's fractional product leadership practice. It supports warm leads — visitors arrive after a conversation and are validating their gut feeling, not discovering Beerock for the first time. The target audience is Series A-D founders/executives who need product leadership without full-time overhead.

**Live URL**: https://beerock.vercel.app
**GitHub**: https://github.com/beerock/beerock

## Design Principles

- Loads instantly (no JS framework overhead)
- Reads in under 60 seconds
- Single clear CTA (Book a Call via Calendly)
- Feels like talking to a real person — not a template or AI-generated
- **Aesthetic: Warm Editorial** — cool calm foundation with warm human energy on top. Authority without coldness, warmth without being soft.

## Architecture

Static HTML/CSS site with no build step, no transpilation, no bundling, and no package.json:

- **index.html** — Single-page document with sections: nav, hero, client logos, "Where I Help", "Why Me" proof points, CTA, and footer
- **styles.css** — All styling, including CSS custom properties design system, responsive breakpoints, and component styles
- **favicon.svg** — SVG favicon

To develop, open `index.html` in a browser or use any static file server.

## Design System (styles.css)

- **Colors**: Warm editorial palette as CSS variables (`--bg: #FAF9F7` warm cream, `--text: #2C2420` dark brown, `--accent: #B86B4A` terracotta, `--muted: #9A8B80` warm gray)
- **Typography**: Fraunces (serif, display/headlines), Work Sans (sans-serif, body), loaded from Google Fonts
- **Fluid sizing**: `clamp()` for responsive typography
- **Layout**: Max-width 900px, CSS Grid for hero and proof-grid, Flexbox for nav and problem statements
- **Responsive breakpoints**: 1024px (desktop), 768px (tablet/mobile transition)
- **Transitions**: Consistent 0.2s ease on interactive elements

Always use existing CSS custom properties for colors and spacing rather than hardcoded values.

## Deployment

Hosted on Vercel with automatic deploys from `main` branch on GitHub. No build command needed — Vercel serves static files directly. DNS for beerock.com still needs to be pointed to Vercel.

## Backlog

### MVP Launch: DNS Switch
**Status:** Pending | **Priority:** High

Point beerock.com to Vercel and update all `beerock.vercel.app` references to `beerock.com`:
- OG meta URLs in `index.html` (og:url, og:image, twitter:image)
- Live URL in this file

## External Integrations

- **Calendly**: CTA buttons link to `https://calendly.com/brockbusby/30min`
- **Google Fonts**: Fraunces and Work Sans via preconnect + stylesheet link

## Conventions

- Semantic HTML5 elements (nav, main, section, footer)
- External links use `target="_blank" rel="noopener"`
- CSS follows a section-comment organization pattern matching the HTML structure

## Git Branch Safety

**At the start of every session**, before making any file changes:

1. Check current branch: `git branch --show-current`
2. **If on `main`:** Stop and alert the user. Show available branches with `git branch -a` and suggest creating a feature branch based on the task.
3. **If on a feature branch:** Confirm with user — continue on current branch or switch?
4. Once confirmed, proceed for the rest of the session without re-prompting.

**Branch naming:** `feature/`, `fix/`, `docs/`, `refactor/`

## Always Do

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
