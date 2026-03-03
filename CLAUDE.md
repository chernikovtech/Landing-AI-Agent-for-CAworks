# CLAUDE.md — CAworks AI Landing Page

## Project Overview

Static landing page for **CAworks AI**, an intelligent AI sales assistant for small and medium businesses. The product handles customer conversations 24/7 across Instagram, Telegram, and WhatsApp.

## Repository Structure

```
Landing-AI-Agent-for-CAworks/
├── index.html    # Complete landing page (HTML + CSS + JS, single file)
├── README.md     # Deployment instructions and contact info
└── CLAUDE.md     # This file
```

This is a **zero-dependency, single-file static site** — all markup, styles, and scripts live in `index.html`.

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks, no build tools
- **Google Fonts** — Inter font family (loaded via CDN)
- **No package manager** — no `package.json`, `requirements.txt`, or similar
- **No build process** — serve `index.html` directly

## Architecture of `index.html`

The file (~980 lines) is organized in this order:

1. **`<head>`** — meta tags, Google Fonts link, `<style>` block
2. **`<style>` block** — all CSS using CSS custom properties (`:root` vars)
3. **`<body>` sections** (in order):
   - `<nav>` — fixed top navigation with mobile hamburger menu
   - `#hero` — headline, subtitle, CTA buttons
   - `#problem` — business pain points grid
   - `#solution` — how CAworks AI solves those problems
   - `#features` — product feature cards
   - `#channels` — supported messaging platforms
   - `#process` — 4-step setup flow
   - `#pricing` — three pricing tiers
   - `#demo` — call-to-action with contact methods
   - `#faq` — accordion-style FAQ (6 questions)
   - `#contact` — contact channels
   - `<footer>` — copyright
4. **`<script>` block** — mobile menu toggle, FAQ accordion, scroll-reveal via `IntersectionObserver`

### CSS Custom Properties

All theme colors and radii are defined as CSS variables in `:root`:
- `--bg`, `--bg2`, `--bg3` — background layers
- `--surface`, `--surface2` — card/panel fills
- `--border`, `--border2` — border colors
- `--text`, `--text2`, `--text3` — text hierarchy
- `--accent`, `--accent2`, `--accent3` — brand purple/cyan
- `--green` — success/highlight color
- `--radius`, `--radius-sm` — border radii

## Development Workflow

### Local Development

Open `index.html` directly in a browser, or serve it with any static server:

```bash
# Python
python3 -m http.server 8000

# Node (npx)
npx serve .
```

### Deployment

Deployed via **GitHub Pages**:
1. Repository Settings → Pages
2. Source: branch `main`, folder `/ (root)`

### No Build / Lint / Test Steps

There are no build commands, linters, formatters, tests, or CI/CD pipelines configured. Changes are validated visually in a browser.

## Conventions

- **Single-file architecture** — keep all HTML, CSS, and JS in `index.html` unless splitting becomes necessary
- **No external JS libraries** — use vanilla DOM APIs (`querySelector`, `classList`, `IntersectionObserver`)
- **CSS custom properties** — use `:root` variables for colors and spacing; do not hardcode hex values
- **Responsive design** — use `clamp()` for fluid typography, media queries for layout shifts, mobile-first hamburger menu
- **Semantic HTML** — use `<section>`, `<nav>`, `<footer>`, heading hierarchy
- **Scroll animations** — elements use the `.reveal` class with `IntersectionObserver` for fade-in on scroll

## Key Business Details (for content accuracy)

- **Product**: AI sales assistant for SMBs
- **Channels**: Instagram, Telegram, WhatsApp
- **Pricing**: One-time setup $950; ongoing $10–50/mo (AI) + $5–20/mo (hosting)
- **Contact**: progprogect@gmail.com, Telegram @volknick, WhatsApp +375255092206
