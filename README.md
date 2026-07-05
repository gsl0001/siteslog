# SitesLog Static Site

This folder is the deployable public website package, served at `https://gsl0001.github.io/siteslog/` (repo `gsl0001/siteslog`, GitHub Pages). All internal links are relative so the site works from any host or subpath. Do not reference `sitelogs.app` — that domain belongs to a third party.

Required production routes:

- `/privacy/`
- `/terms/`
- `/support/`
- `/delete-data/`
- `/robots.txt`
- `/sitemap.xml`

Deploy the contents of `site/` to any static host that can serve those paths, then flip `PUBLIC_LEGAL_PAGES_LIVE` in `src/constants/product.ts` only after the URLs load in a browser.

Before deployment:

```bash
npm run site:check
```
