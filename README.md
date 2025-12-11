# Takusapo

A modern web application built with [Astro](https://astro.build) focused on speed, simplicity, and great developer experience. This repository contains the source code for the Takusapo site.

[![Astro](https://img.shields.io/badge/astro-4.x-ff5d5d?logo=astro&logoColor=white)](https://astro.build)
[![JavaScript](https://img.shields.io/badge/JavaScript-ESNext-f7df1e?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS](https://img.shields.io/badge/CSS-Modern-2965f1?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

> Tech composition: Astro (~94.1%), JavaScript (~5.3%), CSS (~0.6%)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Development](#development)
- [Building & Deployment](#building--deployment)
- [Configuration](#configuration)
- [Testing & Quality](#testing--quality)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Overview

Takusapo is an Astro-based site that leverages partial hydration and island architecture to deliver fast, content-rich pages with minimal JavaScript. It’s designed for maintainability and performance out of the box.

Use cases:
- Static site or blog with dynamic components
- Marketing site with great Lighthouse scores
- Documentation or content-heavy site with excellent SEO

## Features

- Ultra-fast static rendering with Astro
- Island architecture for interactive components
- Modern JavaScript (ESNext) and modular CSS
- Image optimization and assets pipeline
- SEO-friendly metadata and sitemap support
- Configurable deployment targets (Vercel/Netlify/Static)
- Easy content authoring with Markdown/MDX (if enabled)

## Screenshots

Add screenshots or GIFs here to showcase pages or components.

```
./public/images/screenshot-home.png
./public/images/screenshot-component.png
```

## Tech Stack

- Framework: Astro
- Language: JavaScript (ESNext)
- Styling: CSS (utility or component-level)
- Optional: MDX/Markdown content, icon sets, and integrations

## Project Structure

An Astro project typically looks like this:

```
.
├── public/                # Static assets
├── src/
│   ├── components/        # Reusable UI components (.astro/.jsx)
│   ├── layouts/           # Page layouts
│   ├── pages/             # Route-based pages
│   ├── styles/            # Global or modular CSS
│   └── data/              # JSON, YAML, or content helpers
├── astro.config.mjs       # Astro configuration
├── package.json
└── tsconfig.json          # Optional if TypeScript is used
```

Your repository may differ; update this section to reflect the actual structure.

## Getting Started

Prerequisites:
- Node.js 18+ (recommended)
- npm, pnpm, or yarn

Install dependencies:
```bash
# Using npm
npm install

# Or pnpm
pnpm install

# Or yarn
yarn
```

Run the development server:
```bash
npm run dev
```

By default, Astro serves at:
- Local: http://localhost:4321
- Network: visible with `--host` flag

## Development

Common scripts:
```bash
# Start dev server
npm run dev

# Type-check (if TypeScript enabled)
npm run typecheck

# Lint (if ESLint configured)
npm run lint

# Format (if Prettier configured)
npm run format

# Build for production
npm run build

# Preview built site locally
npm run preview
```

Recommended practices:
- Use .astro components for islands and minimal JS
- Keep components small and focused
- Co-locate styles with components when possible
- Prefer static data where feasible; fetch on the server

## Building & Deployment

Build:
```bash
npm run build
```

Deployment options:
- Static hosting (e.g., GitHub Pages, Netlify, Vercel)
- Node adapter for SSR (if required)

Example: Deploy to Vercel
1. Install adapter:
   ```bash
   npm i -D @astrojs/vercel
   ```
2. Update `astro.config.mjs`:
   ```js
   import { defineConfig } from 'astro/config';
   import vercel from '@astrojs/vercel/static'; // or @astrojs/vercel/server

   export default defineConfig({
     output: 'server', // or 'static' based on needs
     adapter: vercel(),
   });
   ```
3. Push to GitHub and connect the repo in Vercel.

Example: Deploy to Netlify
1. Install adapter:
   ```bash
   npm i -D @astrojs/netlify
   ```
2. Update `astro.config.mjs` with `adapter: netlify()`.

For static hosting, ensure the build outputs to `dist/` and upload that directory.

## Configuration

Key files:
- `astro.config.mjs`: site config, integrations, adapters
- `package.json`: scripts and dependencies
- `.env` / `.env.*`: environment variables (if needed)

Environment variables:
- Add secrets (API keys, endpoints) via `.env` and do not commit them.
- Use `import.meta.env` within Astro.

SEO:
- Set `site` in `astro.config.mjs` for correct sitemap and canonical URLs.
- Add meta tags in layouts (title, description, open graph).

## Testing & Quality

Suggested setup:
- ESLint for linting
- Prettier for formatting
- Playwright/Vitest for component or integration tests (optional)

Example scripts:
```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write .",
    "test": "vitest",
    "typecheck": "tsc --noEmit"
  }
}
```

## Contributing

Contributions are welcome!
- Fork the repo
- Create a feature branch: `feat/some-feature`
- Commit with conventional messages
- Open a pull request with a clear description and screenshots

Please open an issue for bugs or feature requests before large changes.

## Roadmap

- Improve accessibility and Lighthouse scores
- Add content authoring pipeline (Markdown/MDX)
- Introduce CSS tooling (e.g., Tailwind/PostCSS) if desired
- Set up CI for lint/test/build checks
- Add i18n support if needed

## License

Specify your license here (e.g., MIT). If none is chosen, consider adding one:
- Create `LICENSE` with an appropriate SPDX identifier.

## Acknowledgements

- [Astro](https://astro.build) for the framework
- Open-source community for tools and integrations

---

Maintainer: @bachboy0

If you have questions or feedback, please open an issue or start a discussion.
