# 大阪タクサポ (Osaka Taxi Support)

A real-time information hub for taxi drivers in the Osaka area, built with [Astro](https://astro.build) and deployed on Cloudflare Pages. The application provides live camera feeds, traffic conditions, and transportation status to help drivers make informed decisions.

[![Astro](https://img.shields.io/badge/astro-5.x-ff5d5d?logo=astro&logoColor=white)](https://astro.build)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.x-38bdf8?logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages-f38020?logo=cloudflare&logoColor=white)](https://pages.cloudflare.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-Enabled-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Development](#development)
- [Building & Deployment](#building--deployment)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [License](#license)

## Overview

大阪タクサポ (Osaka Taxi Support) is a web application designed specifically for taxi drivers operating in the Osaka metropolitan area. It provides real-time information to help drivers:

- Monitor live camera feeds from key taxi locations (Shin-Osaka Station, Osaka Station, Kita-Shinchi, etc.)
- Check Shinkansen (bullet train) operation status for passenger flow predictions
- View live conditions at Kansai International Airport taxi stands
- Access quick links to transportation-related resources

The application uses Astro's island architecture for optimal performance and is deployed on Cloudflare's edge network for low-latency access across Japan.

**Key Use Cases:**
- Real-time monitoring of taxi waiting areas and stands
- Traffic and passenger flow assessment
- Quick access to transportation status information
- Mobile-friendly interface for on-the-go access

## Features

- **Live Camera Feeds**: Real-time YouTube streams from multiple locations
  - 新大阪駅待機場 (Shin-Osaka Station Waiting Area)
  - 新大阪駅乗り場 (Shin-Osaka Station Taxi Stand)
  - 新御堂筋 (Shin-Midosuji Avenue)
  - 大阪駅 (Osaka Station)
  - 北新地本通 (Kita-Shinchi Main Street)
- **Shinkansen Status**: Embedded JR Central operation information
- **Airport Cameras**: Dedicated page for Kansai International Airport
- **Responsive Design**: Optimized for mobile devices and tablets
- **Fast Performance**: Static generation with edge deployment
- **Auto-play Streams**: Muted video playback for quick monitoring

## Tech Stack

### Core Technologies
- **Framework**: [Astro](https://astro.build) 5.16.5 - Modern static site generator
- **Styling**: [Tailwind CSS](https://tailwindcss.com) 4.1.18 - Utility-first CSS framework
- **Language**: TypeScript/JavaScript (ESNext)
- **Runtime**: Node.js 18+

### Deployment
- **Platform**: [Cloudflare Pages](https://pages.cloudflare.com) - Edge deployment
- **Adapter**: @astrojs/cloudflare 12.6.12 - Astro to Cloudflare integration
- **CLI**: Wrangler 4.54.0 - Cloudflare development tool

### External Integrations
- **YouTube API**: Live camera stream embeds
- **JR Central**: Shinkansen operation status iframe

## Project Structure

```
takusapo/
├── public/                      # Static assets
│   └── favicon.svg             # Site favicon
├── src/
│   ├── assets/                 # Build-time processed assets
│   ├── components/             # Reusable Astro components
│   │   ├── Linkbutton.astro   # Navigation link component
│   │   ├── Maincontent.astro  # Main homepage content
│   │   ├── Shinkanseninfo.astro # Shinkansen status display
│   │   ├── Youtubecambutton.astro # Camera control buttons
│   │   └── Youtubeembed.astro # YouTube stream grid
│   ├── layouts/                # Page layouts
│   │   ├── Header.astro       # Site header with branding
│   │   ├── Footer.astro       # Footer with copyright & disclaimer
│   │   └── Layout.astro       # Base HTML layout
│   ├── pages/                  # Route-based pages
│   │   ├── index.astro        # Homepage (/)
│   │   └── kanku.astro        # Kansai Airport page (/kanku/)
│   └── styles/
│       └── global.css          # Global CSS styles
├── astro.config.mjs            # Astro configuration
├── package.json                # Dependencies and scripts
├── tsconfig.json               # TypeScript configuration
├── wrangler.jsonc              # Cloudflare Workers config
├── ARCHITECTURE.md             # Detailed architecture documentation
└── LICENSE                     # MIT License
```

## Getting Started

### Prerequisites

- **Node.js**: Version 18 or higher (recommended: latest LTS)
- **npm**: Comes with Node.js (or use pnpm/yarn)
- **Git**: For cloning the repository

### Installation

1. Clone the repository:
```bash
git clone https://github.com/bachboy0/takusapo.git
cd takusapo
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to:
```
http://localhost:4321
```

The site will automatically reload when you make changes to the source files.

## Development

### Available Scripts

```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Run Astro CLI commands
npm run astro
```

### Development Guidelines

1. **Component Development**
   - Create reusable `.astro` components in `src/components/`
   - Use Astro's component syntax for optimal performance
   - Keep components focused and single-purpose

2. **Styling**
   - Use Tailwind CSS utility classes
   - Add custom styles in `src/styles/global.css` if needed
   - Follow responsive-first design principles

3. **Pages**
   - Add new pages in `src/pages/` directory
   - File names map directly to routes (e.g., `about.astro` → `/about/`)
   - Use layouts for consistent structure

4. **External Content**
   - All embedded content must use HTTPS
   - Set proper `loading="lazy"` for iframes
   - Test responsive behavior across devices

## Building & Deployment

### Production Build

Build the site for production:
```bash
npm run build
```

This generates optimized static files in the `./dist/` directory.

### Preview Production Build

Test the production build locally:
```bash
npm run preview
```

### Deploy to Cloudflare Pages

#### Option 1: Automatic Deployment (Recommended)

1. Push your code to GitHub
2. Connect your repository to Cloudflare Pages
3. Configure build settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
4. Cloudflare will automatically deploy on every push

#### Option 2: Manual Deployment with Wrangler

```bash
# Install Wrangler CLI globally (if not already installed)
npm install -g wrangler

# Build the project
npm run build

# Deploy to Cloudflare Pages
wrangler pages deploy dist
```

### Environment Variables

If you need to add environment variables:

1. Create a `.env` file in the project root (DO NOT commit this file)
2. Add your variables:
   ```
   PUBLIC_API_KEY=your_key_here
   ```
3. Access in your code using `import.meta.env.PUBLIC_API_KEY`
4. Add production variables in Cloudflare Pages dashboard

## Architecture

For detailed architecture documentation, see [ARCHITECTURE.md](./ARCHITECTURE.md).

**Key architectural features:**
- **Island Architecture**: Minimal JavaScript for optimal performance
- **Edge Deployment**: Global CDN via Cloudflare for low latency
- **Component-Based**: Reusable Astro components
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **External Integrations**: YouTube embeds and JR Central iframe

## Contributing

Contributions are welcome! Here's how you can help:

### Reporting Issues

- Check existing issues before creating a new one
- Provide clear reproduction steps
- Include screenshots for UI issues
- Mention your browser/device information

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. Make your changes following the development guidelines
4. Test your changes thoroughly
5. Commit with clear, descriptive messages:
   ```bash
   git commit -m "feat: add traffic alert feature"
   ```
6. Push to your fork and submit a pull request
7. Include screenshots/videos for UI changes

### Code Style

- Follow existing code patterns and conventions
- Use TypeScript types where applicable
- Write descriptive component and variable names
- Keep functions small and focused
- Add comments for complex logic

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## Safety Notice

**重要 (Important)**: 
運転中の使用は絶対に避けてください。必ず安全な場所に停車してからご利用ください。

When using this application, always ensure you are safely parked. Never use while driving.

---

**Maintainer**: [@bachboy0](https://github.com/bachboy0)

For questions, issues, or feature requests, please [open an issue](https://github.com/bachboy0/takusapo/issues) on GitHub.
