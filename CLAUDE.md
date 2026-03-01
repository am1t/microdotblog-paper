# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Paper" — a Hugo theme (v6.29.0) ported and customized for [Micro.blog](https://micro.blog). Installed as a Micro.blog plugin, it renders as a clean one-column blog. Compatible with Hugo 0.91 on Micro.blog.

## Commands

Uses **pnpm** as the package manager.

```bash
pnpm dev          # Kill any running Hugo, then watch CSS + start Hugo dev server
pnpm dev:css      # Watch/compile TailwindCSS: assets/app.css → assets/main.css
pnpm dev:server   # Hugo dev server using exampleSite/
pnpm build        # Build the Hugo site with minification
```

Prettier is configured for formatting (single quotes, TailwindCSS class sorting):
```bash
npx prettier --write .
```

## Architecture

### CSS Pipeline

- **`assets/app.css`** — TailwindCSS v4 source. Edit this for styles. Uses `@import 'tailwindcss'`, `@plugin '@tailwindcss/typography'`, and `@custom-variant dark`.
- **`assets/main.css`** — Generated output from the TailwindCSS CLI. **Do not edit directly.**
- **`assets/custom.css`** — Hand-written CSS for Micro.blog-specific UI (conversation threads, avatar, archive categories, reply plugins). References `app.css` via `@reference './app.css'`.

In production, Hugo concatenates `main.css` + `custom.css` and minifies them into a single stylesheet. A separate `custom.css` link is also served with a `theme_seconds` cache-busting query param for Micro.blog plugin compatibility.

### Hugo Templates

- **`layouts/_default/baseof.html`** — Root template. Computes three `$.Scratch` values used by all child templates:
  - `bg_color`: maps `params.color` (linen/wheat/gray/light) to hex values
  - `social_list`: filters `site.Params` for configured social networks
  - `avatar_url`: resolves avatar (direct URL or Gravatar MD5 hash)

- **`layouts/partials/header.html`** — Renders site title, dark mode toggle (uses `theme.png`/`theme.svg`), mobile hamburger menu, nav links (supports `redirect_url` on menu items), and social icon links. Dark mode is stored in `localStorage` and respects `prefers-color-scheme`.

- **`layouts/partials/head.html`** — Loads CSS, preloads icons/avatar, conditionally loads highlight.js, KaTeX/MathJax, favicon (defaults to `https://micro.blog/{username}/favicon.png`), and production-only SEO tags.

- **`layouts/partials/microblog_head.html`** — Micro.blog IndieWeb integration: IndieAuth, Micropub, Microsub, Webmention endpoints. Also injects CSS/HTML from `site.Params.plugins_css` and `site.Params.plugins_html`.

- **`layouts/_default/single.html`** — Post view. Supports: category tags, Micro.blog reply plugins (`reply-by-email.html`, `conversation-link.html`), post navigation, Micro.blog conversation thread (`include_conversation`), Disqus, GraphComment, giscus, and Mermaid diagrams.

### Social Icons

SVG files in `static/` (twitter, github, instagram, linkedin, mastodon, threads, bluesky, microdotblog, rss, buymeacoffee). Referenced in the header via CSS custom property `--url: url(./{name}.svg)`. To add a new social network: add its SVG to `static/`, add the param name to the `$social_params` slice in `baseof.html`, add URL construction logic in `header.html`, and add a field to `plugin.json`.

### Micro.blog Plugin Configuration

`plugin.json` defines the plugin settings UI shown in Micro.blog's dashboard. Configurable params: `twitter`, `github`, `instagram`, `microdotblog`, `mastodon`, `linkedin`, `threads`, `bluesky`, `color`, `favicon`, `hide_categories_on_archive`, `rss`.

### Color Themes

Four built-in background colors via `params.color`: `linen` (#faf8f1, default), `wheat` (#f8f5d7), `gray` (#fbfbfb), `light` (#fff). The color is injected as a CSS custom property `--bg` on the `<html>` element.
