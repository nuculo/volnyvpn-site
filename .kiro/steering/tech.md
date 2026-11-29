---
inclusion: always
---

# Technical Stack & Build Conventions

## Core Stack
- **Static Site Generator:** Hugo Extended (`>= 0.146.0`, pinned to `0.170.1` in CI) initialized as Go Module `github.com/nuculo/volnyvpn-site`.
- **Theme:** [Hextra](https://github.com/imfing/hextra) (`github.com/imfing/hextra` via `hugo.yaml` `module.imports`).
- **Default Theme Mode:** Locked to dark mode by default (`params.theme.default: dark`, `displayToggle: true`) with custom obsidian/slate/cyan/emerald styling in `assets/css/custom.css`.
- **Search:** Built-in client-side **FlexSearch** (`params.search.type: flexsearch`).

## Hextra v0.13+ Shortcode Rules
- **Tabs:** Use `{{< tabs >}}` with named child `{{< tab name="..." selected=true >}}` blocks. Do **not** pass deprecated `items="..."` or `defaultIndex="..."` attributes on `tabs`.
- **Icons:** Only reference icon keys verified to exist in Hextra's built-in `data/icons.yaml` (e.g., `shield-check`, `server`, `globe-alt`, `refresh`, `lightning-bolt`, `credit-card`, `desktop-computer`, `device-mobile`, `terminal`, `chip`, `download`, `telegram`, `lock-closed`). Unknown icon names trigger `errorf` build failures.
- **Steps:** Wrap `### Step N` headings inside `{{% steps %}} ... {{% /steps %}}` (percent delimiters so Markdown inside steps renders cleanly).

## Verification & Deployment
- **Local Dev Server:** `hugo server -D --disableFastRender`
- **Production Build Check:** `hugo --gc --minify` (must complete with exit code `0` and zero warnings).
- **Hosting & Domain Cutover:**
  - **Staging (Active):** Deployed via `.github/workflows/hugo.yaml` (`configure-pages@v5`, `upload-pages-artifact@v3`, `deploy-pages@v4`) to `https://nuculo.github.io/volnyvpn-site/`. `static/CNAME` is intentionally omitted during staging so the live `volnyvpn.com` Netlify deployment remains untouched.
  - **Production Cutover (`volnyvpn.com`):** When ready to switch DNS from Netlify to GitHub Pages, restore `static/CNAME` containing `volnyvpn.com` and point apex/www records to GitHub Pages.
