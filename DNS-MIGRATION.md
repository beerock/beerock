# DNS Migration Plan

Migrate `beerock.com` to the new credibility site (Vercel) and move Beerock Studios to `studios.beerock.com` (Squarespace).

## Pre-Migration

- [ ] Add `beerock.com` as a domain in Vercel dashboard (www already configured)
- [ ] Add `studios.beerock.com` as a custom domain in Squarespace dashboard
- [ ] Note the CNAME target Squarespace provides (typically `ext-cust.squarespace.com`)

## Cloudflare DNS Changes

1. **`studios` CNAME** → Squarespace target (set to DNS-only / gray cloud — Squarespace needs to provision its own SSL)
2. **Root `beerock.com`** → `76.76.21.21` (Vercel A record) or CNAME flattened to `cname.vercel-dns.com`
3. **`www`** — Already configured, redirects to `beerock.com`

## FTW.in Redirect

- Update FTW.in redirect target from `beerock.com` → `studios.beerock.com`
- (Wherever FTW.in DNS/redirect is managed — Cloudflare, Namecheap, or other)

## Post-Migration Verification

- [ ] `beerock.com` loads the new credibility site with SSL
- [x] `www.beerock.com` redirects to `beerock.com`
- [ ] `studios.beerock.com` loads Beerock Studios with SSL
- [ ] `FTW.in` redirects to `studios.beerock.com`
- [ ] Calendly CTA still works on `beerock.com`

## Post-DNS Code Updates

- [ ] Update OG meta URLs in `index.html` (`beerock.vercel.app` → `beerock.com`)
- [ ] Update Live URL in `CLAUDE.md`

## Cloudflare Note

Squarespace can be finicky with Cloudflare's proxy (orange cloud). Set the `studios` CNAME to **DNS-only (gray cloud)** so Squarespace can provision its own SSL certificate.
