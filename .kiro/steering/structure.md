---
inclusion: always
---

# Repository Structure & Multilingual (i18n) Architecture

## Directory Layout
```text
.
├── .github/workflows/hugo.yaml   # Official GitHub Pages CI/CD pipeline
├── .kiro/steering/               # Living steering docs for AI agents & maintainers
├── assets/css/custom.css         # Obsidian/slate dark theme & cyan/emerald accents
├── content/
│   ├── en/                       # Default language -> served at /
│   ├── ru/                       # Русский -> served at /ru/
│   ├── de/                       # Deutsch -> served at /de/
│   ├── es/                       # Español -> served at /es/
│   ├── pt/                       # Português -> served at /pt/
│   └── tr/                       # Türkçe -> served at /tr/
├── i18n/                         # Navbar & UI translation bundles (en, ru, de, es, pt, tr)
├── static/
│   ├── CNAME                     # Custom domain: volnyvpn.com
│   ├── favicon.svg               # Vector VolnyVPN "V" mark
│   └── images/logo.svg           # Navbar VolnyVPN "V" brand mark
├── go.mod / go.sum               # Hugo Go Module dependencies (Hextra)
└── hugo.yaml                     # Root configuration, menu, and 6-language matrix
```

## Multilingual Maintenance Rules
1. **Directory-Based i18n:** Never mix `.ru.md` or `.de.md` filename suffixes inside a single directory. Every language lives in its own `content/<lang>/` subtree (`defaultContentLanguage: en`, `defaultContentLanguageInSubdir: false`).
2. **Full-Parity Tier (`en` & `ru`):** Every new guide added under `content/en/docs/` **must** have a complete, native-grade counterpart under `content/ru/docs/` with identical slug and `weight`.
3. **Zero-404 Navbar Guarantee (`de`, `es`, `pt`, `tr`):** Every route referenced in `menu.main` (`/`, `/download/`, `/docs/`, `/docs/billing/`) must exist across all 6 `content/<lang>/` directories so switching languages in the navbar never produces a 404.
4. **Internal Links:** Prefix localized links in non-default languages (`content/<lang>/`) with `/<lang>/...` (e.g., `/ru/download/`, `/de/docs/`), while keeping `content/en/` links rooted at `/...` (`/download/`, `/docs/`).
