# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project summary
This is a static, multi-page HTML/CSS site for a photography equipment store (“Shutter & Steel”). There is no build system, backend, or JavaScript tooling configured in the repo.

## Common commands (Windows / PowerShell)
Open the site locally:
- Open the homepage directly:
  - `Start-Process .\index.html`

Serve locally over HTTP (recommended if you want URLs like `http://localhost:8000/`):
- Python (if installed):
  - `python -m http.server 8000`
  - then open `http://localhost:8000/index.html`

Notes:
- There are no configured commands for linting or automated tests (no `package.json`, `Makefile`, etc.).

## High-level structure / architecture

### Pages are standalone HTML documents with a shared layout pattern
Top-level HTML pages:
- `index.html` is the homepage.
- Category pages: `cameras.html`, `lenses.html`, `tripods.html`, `accessories.html`, `lighting.html`.
- `services.html` describes service tiers.
- `contact.html` contains a demo contact/order form (`action="#"`; no data is sent).
- `featured.html` is not a normal page in the nav: it’s embedded by the homepage via an `<iframe>`.

Most pages repeat the same layout blocks:
- Sticky header (`.site-header`) with brand block and primary nav (`.nav-list`).
- Main content wrapped by `.site-wrap` and composed of `.panel` sections.
- Footer (`.site-footer`) with a “Back to top” anchor.

Navigation convention:
- Each page sets `aria-current="page"` on its own nav link (this is how the active page is highlighted).

### Styling is centralized in `styles.css`
`styles.css` defines the site “design system” and most reusable building blocks:
- Theme variables in `:root` (dark background + orange accent).
- Common layout primitives:
  - `.site-wrap` for a centered max-width container.
  - `.panel` for bordered/raised content sections.
  - `.grid` + `.card` for responsive product/category grids.
  - `.product-table` for tables (with header styling and alternating rows).
  - `.form` for the contact form layout and control styling.
- Responsive behavior: a single breakpoint around `820px` adjusts header/nav layout and the homepage’s two-column “kicker” section.

### Assets
- `assets/images/` contains the logo and decorative SVGs used across pages (icons, background grid).

### Homepage-specific composition
- `index.html` embeds `featured.html` inside an iframe (`.featured-frame`).
- The homepage also includes “external resources” links using the `.external` class, which has explicit `:link` / `:visited` styling in CSS.
