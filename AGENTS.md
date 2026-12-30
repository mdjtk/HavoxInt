# Havox International - Project Context

## Domain & DNS
- **WWW domain**: `www.havoxinternational.com` - deployed on Vercel
- **Non-WWW domain**: `havoxinternational.com` - redirects via 308 to www (configured in vercel.json)
- DNS points non-www to different IPs than www; the redirect only works when traffic reaches Vercel

## Deployment
- **Vercel project**: Connected to GitHub repo `mdjtk/HavoxInt`
- **Default branch**: `main` - Vercel auto-deploys from this branch
- **Branch note**: There are two remote branches (`main` and `master`). Always push to `main` (not `master`) for deployment to trigger.

## SEO Status
- **robots.txt**: ✅ Accessible at `https://www.havoxinternational.com/robots.txt`
- **Sitemap**: ✅ Accessible at `https://www.havoxinternational.com/sitemap.xml`
- **Google Search Console**: verification file exists at root
- **Google Issue**: `https://havoxinternational.com/` shows "No information available" in search results

## Key Files
- `vercel.json` - Contains redirects (non-www→www), rewrites, security headers, cache config
- `robots.txt` - Allows all crawlers, references sitemap
- `sitemap.xml` - Lists all pages, last updated June 2026

## Recent Work Summary
- Added non-www → www 301 redirect in vercel.json
- Restored robots.txt
- Fixed SEO meta tags across all pages (lang, keywords, canonical, OG/Twitter tags)
- Added Google Search Console verification file
- Added Vercel Analytics
- Optimized images (PNG→WebP)
- Added JSON-LD schemas
- Fixed WhatsApp number
- Fixed team member bio typo
- Fixed font sizes and zoom
