# NOVA — Product Landing Page

A responsive, single-page SaaS workspace concept built with semantic HTML, CSS and vanilla JavaScript. The page presents product positioning, feature concepts, a workflow, a starter pricing panel and calls to action.

## 🌐 Live Demo

🚀 Visit NOVA Website (https://vinodsable.github.io/nova-saas-landing-page/)

## Preview

Open `index.html` in a browser. For local development, use VS Code with the Live Server extension or run any static file server from the project directory.

## Technology

- HTML5
- CSS3 (Grid, Flexbox, responsive media queries)
- Vanilla JavaScript
- Google Fonts (DM Sans and Manrope), with system fallbacks

No package manager, framework or build step is required.

## Project structure

```text
nova-landing-page/
├── index.html
├── README.md
├── .gitignore
├── robots.txt
├── QA-REPORT.txt
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Features

- Responsive landing page layout
- Mobile navigation with outside-click and Escape-key handling
- Keyboard-visible focus styles
- Scroll-reveal effects with reduced-motion support and a no-IntersectionObserver fallback
- On-page section navigation
- Basic title, description, theme-color and social-sharing metadata

## Run locally

1. Clone or download the repository.
2. Open the project directory.
3. Open `index.html` directly, or start Live Server in VS Code.
4. Visit the local address shown by your development server.

## Deploy to GitHub Pages

1. Push the project files to the root of a GitHub repository (or configure Pages to use the folder containing `index.html`).
2. In the repository, open **Settings → Pages**.
3. Select the deployment branch and folder, then save.
4. Wait for the Pages build and open the published URL.

This is a static site and is compatible with GitHub Pages. If it is deployed under a project subpath, retain the relative CSS and JavaScript paths.

## Before using this as a live business website

This repository is a front-end concept, not a working SaaS application. The dashboard is illustrative; it does not connect to a database, authentication provider, analytics service or team workspace. Login and signup flows are not implemented. The calls to action currently navigate to the contact section and need to be connected to a real signup or contact flow.

The original page contained sample customer names, customer logos, ratings and performance claims. Those unsupported claims have been removed or replaced with descriptive product-concept content. Add verified customer stories, metrics and partner marks only when you have permission and evidence.

Update the brand, pricing, product capabilities, contact details and legal information before presenting NOVA as an operating service. Google Fonts require an internet connection; local system fallbacks are provided.

## SEO and publishing notes

- The page includes a descriptive title, meta description, theme color and basic Open Graph/Twitter metadata.
- No canonical URL is set because the final production domain is not known.
- Add a sitemap and a canonical URL after choosing the public domain and final URL structure.
- `robots.txt` permits crawling; it does not guarantee indexing.
- Add a real social preview image when one is available.

## Quality checks and known limits

- Source-level checks: reviewed internal fragment links, local asset references, script syntax and responsive breakpoints.
- Browser-based visual, keyboard and cross-device testing must still be performed in real browsers before a production release.
- No automated Lighthouse, screen-reader or browser compatibility test has been run as part of this delivery.
