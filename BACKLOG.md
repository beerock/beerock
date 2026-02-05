# Backlog

## MVP Launch

### DNS Switch
**Status:** Pending | **Priority:** High

Two steps once DNS is configured:
1. Point beerock.com DNS to Vercel (done in domain registrar + Vercel dashboard)
2. After DNS is live, update all `beerock.vercel.app` URLs back to `beerock.com`:
   - OG meta URLs in `index.html` (og:url, og:image, twitter:image)
   - Live URL in CLAUDE.md
