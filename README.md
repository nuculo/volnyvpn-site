# VolnyVPN Site (`volnyvpn.com`)

Official multilingual landing page, download hub, and user documentation portal for **VolnyVPN** (by **Nuculo Incorporated**), built with **Hugo Extended** and the **Hextra** theme.

## Features

- **High-Trust Dark Engineering UI:** Locked-in dark default with obsidian/slate surfaces, cyan/emerald accents, and client-side FlexSearch.
- **6-Language Directory-Based i18n:**
  - `en` (`/`) — Full Landing, Download Hub, and complete 7-page Documentation Portal
  - `ru` (`/ru/`) — Full native Russian Landing, Download Hub, and complete 7-page Documentation Portal
  - `de` (`/de/`), `es` (`/es/`), `pt` (`/pt/`), `tr` (`/tr/`) — Localized Landing, Download Hub, Quick Start, and Billing pages
- **Automated GitHub Pages Deployment:** `.github/workflows/hugo.yaml` + `static/CNAME` (`volnyvpn.com`).
- **AI-Maintainer Ready:** Living steering guides in `.kiro/steering/`.

## Local Development

Prerequisites: **Go >= 1.24** and **Hugo Extended >= 0.146**.

```bash
# Fetch/tidy Hextra theme module
hugo mod tidy

# Start live-reload local server at http://localhost:1313
hugo server --disableFastRender

# Run full production build into ./public
hugo --gc --minify
```
