# CLAUDE.md — CAworks AI Landing Page

## Project Overview

Static landing page for **CAworks AI**, an AI-powered sales assistant for small-to-medium businesses (SMBs). The product automates customer communication across Instagram, Telegram, and WhatsApp with a one-time setup cost of $950.

**Live URL:** `https://progprogect.github.io/AI-Agents-CRM-LP/`

## Repository Structure

```
/
├── index.html    # Single-file landing page (HTML + CSS + JS, ~980 lines)
├── README.md     # Deployment instructions and contacts
└── CLAUDE.md     # This file
```

This is an intentionally minimal, zero-dependency static site. All markup, styles, and scripts live in a single `index.html` file.

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — embedded `<style>` block with CSS custom properties
- **Vanilla JavaScript** — embedded `<script>` block, no frameworks
- **Google Fonts** — Inter (loaded via `<link>`)
- **No build tools, bundlers, or package managers**

## Development

### Running Locally

Open `index.html` in a browser. No build step or dev server required.

Alternatively, use any static file server:
```bash
python3 -m http.server 8000
# or
npx serve .
```

### Deployment

Deployed via **GitHub Pages** from the `main` branch, root folder (`/`).

1. Repository Settings → Pages
2. Source: `main` branch, `/ (root)` folder
3. Saves automatically

### No Tests, Linters, or CI

There are no test suites, linters, formatters, or CI/CD pipelines configured. Validate changes by opening `index.html` in a browser and checking across viewport sizes.

## index.html Architecture

### Page Sections (in order)

| Section ID    | Purpose                                    |
|---------------|--------------------------------------------|
| (nav)         | Fixed header with logo, links, mobile menu |
| `#hero`       | Main pitch and CTA                         |
| `#problem`    | 3 problem cards                            |
| `#solution`   | Solution benefits + chat preview widget    |
| `#features`   | 6 feature cards                            |
| `#channels`   | Supported messaging platforms              |
| `#process`    | 4-step setup process                       |
| `#pricing`    | One-time $950 pricing                      |
| `#demo`       | Demo video placeholder                     |
| `#faq`        | 6 collapsible FAQ items                    |
| `#contact`    | Email, Telegram, WhatsApp contact cards    |
| (footer)      | Branding and copyright                     |

### CSS (lines ~10–500+)

- **CSS custom properties** defined in `:root` for theming
- Dark theme: `--bg: #06060a`, accents in purple (`#7c3aed`, `#a855f7`) and cyan (`#06b6d4`)
- Fluid typography via `clamp()`
- Mobile-first responsive design with `@media` queries
- Section-by-section organization matching the HTML

### JavaScript (end of file)

Four main features:
- `toggleMobileMenu()` / `closeMobileMenu()` — mobile nav
- `toggleFaq(btn)` — accordion FAQ (auto-closes siblings)
- `IntersectionObserver` — scroll-reveal animations with staggered delays
- Scroll listener — nav shadow on scroll

## Code Conventions

- **CSS classes:** BEM-like naming (`btn-primary`, `nav-links`, `section-label`)
- **Section IDs:** lowercase kebab-case (`#hero`, `#features`, `#process`)
- **JS functions:** camelCase
- **No external dependencies** — keep everything self-contained in `index.html`
- **No comments** in JS unless marking section boundaries
- **Responsive:** always test across mobile/tablet/desktop viewports

## Key Design Tokens

```css
--bg: #06060a;          /* Primary background */
--bg2: #0d0d14;         /* Secondary background */
--bg3: #12121c;         /* Tertiary background */
--text: #f1f1f4;        /* Primary text */
--muted: #888da0;       /* Muted text */
--accent: #7c3aed;      /* Purple accent */
--accent2: #a855f7;     /* Light purple */
--cyan: #06b6d4;        /* Cyan accent */
--green: #10b981;       /* Success/online indicator */
--radius: 16px;         /* Default border radius */
--radius-sm: 10px;      /* Small border radius */
```

## Important Notes for AI Assistants

1. **Single-file architecture** — do not split into separate CSS/JS files unless explicitly asked
2. **No build pipeline** — changes are immediate; just edit `index.html`
3. **Keep it lean** — no frameworks, no npm, no bundlers. This is intentional.
4. **Dark theme** — all new UI must use the existing CSS variables for consistency
5. **Preserve the sales funnel flow** — sections follow a deliberate conversion structure (Problem → Solution → Features → Process → Pricing → Demo → FAQ → Contact)
6. **Mobile responsiveness** — always consider mobile viewports when adding or modifying sections
7. **Content language** — the page content is in English

## Contacts

- **Email:** progprogect@gmail.com
- **Telegram:** [@volknick](https://t.me/volknick)
- **WhatsApp:** +375255092206
