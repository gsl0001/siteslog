# SitesLog Static Site

This repository is the deployable public website for SitesLog, served by GitHub Pages at `https://gsl0001.github.io/siteslog/` (repo `gsl0001/siteslog`). All internal links are relative so the pages work from any host or subpath. Do not reference `sitelogs.app` — that domain belongs to a third party.

Required production routes:

- `/privacy/`
- `/terms/`
- `/support/`
- `/delete-data/`
- `/robots.txt`
- `/sitemap.xml`

The site files live at the repository root; deploying is pushing to `main`, which GitHub Pages serves directly. After a deploy, confirm the routes above load in a browser before flipping `PUBLIC_LEGAL_PAGES_LIVE` in the app repository (`src/constants/product.ts`).
