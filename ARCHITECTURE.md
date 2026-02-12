# Architecture Documentation

## Overview

大阪タクサポ (Osaka Taxi Support) is a web application designed to provide real-time information for taxi drivers in the Osaka area. The application displays live camera feeds, traffic conditions, and transportation status information to help drivers make informed decisions about their routes and waiting locations.

## Technology Stack

### Core Framework
- **Astro 5.16.5**: Static site generator with island architecture
- **Node.js**: Runtime environment (18+ recommended)
- **TypeScript**: Type-safe development support

### Styling
- **Tailwind CSS 4.1.18**: Utility-first CSS framework via Vite plugin
- **@tailwindcss/vite 4.1.18**: Vite integration for Tailwind

### Deployment
- **Cloudflare Pages**: Edge deployment platform
- **@astrojs/cloudflare 12.6.12**: Astro adapter for Cloudflare
- **Wrangler 4.54.0**: Cloudflare development and deployment tool

## Project Structure

```
takusapo/
├── public/                      # Static assets
│   ├── favicon.svg             # Site favicon
│   └── [other static files]
├── src/
│   ├── assets/                 # Build-time assets
│   ├── components/             # Reusable Astro components
│   │   ├── Linkbutton.astro   # Navigation link component
│   │   ├── Maincontent.astro  # Main homepage content
│   │   ├── Shinkanseninfo.astro # Shinkansen status iframe
│   │   ├── Youtubecambutton.astro # YouTube camera controls
│   │   └── Youtubeembed.astro # YouTube live stream grid
│   ├── layouts/                # Page layouts
│   │   ├── Header.astro       # Site header with branding
│   │   ├── Footer.astro       # Site footer with copyright
│   │   └── Layout.astro       # Base HTML layout
│   ├── pages/                  # Route-based pages
│   │   ├── index.astro        # Homepage (/)
│   │   └── kanku.astro        # Kansai Airport page (/kanku/)
│   └── styles/
│       └── global.css          # Global styles
├── astro.config.mjs            # Astro configuration
├── package.json                # Dependencies and scripts
├── tsconfig.json               # TypeScript configuration
└── wrangler.jsonc              # Cloudflare Workers config
```

## Architecture Patterns

### Island Architecture

The application uses Astro's island architecture pattern, where:
- Most content is rendered as static HTML at build time
- Interactive components are hydrated on the client only when needed
- JavaScript is minimized for optimal performance

### Component-Based Design

The application is built with reusable Astro components:
- **Layout Components**: Provide consistent structure (Header, Footer, Layout)
- **Content Components**: Display specific information (Youtubeembed, Shinkanseninfo)
- **Interactive Components**: Handle user interactions (Linkbutton, Youtubecambutton)

### Server-Side Rendering (SSR)

The application is configured with the Cloudflare adapter, enabling:
- Dynamic content rendering at the edge
- Low-latency responses from Cloudflare's global network
- Efficient handling of external API/iframe content

## Key Components

### 1. Homepage (`index.astro`)
- Primary landing page for taxi drivers
- Displays live camera feeds from multiple locations in Osaka
- Shows Shinkansen operation status
- Provides quick links to related resources

**Live Stream Locations:**
- 新大阪駅待機場 (Shin-Osaka Station Waiting Area)
- 新大阪駅乗り場 (Shin-Osaka Station Taxi Stand)
- 新御堂筋 (Shin-Midosuji Avenue)
- 大阪駅 (Osaka Station)
- 北新地本通 (Kita-Shinchi Main Street)

### 2. Kansai Airport Page (`kanku.astro`)
- Dedicated page for Kansai International Airport live cameras
- Displays real-time taxi stand and waiting area conditions

### 3. YouTube Embed Component (`Youtubeembed.astro`)
- Grid layout displaying multiple YouTube live streams
- Responsive design (1 column on mobile, 2 columns on desktop)
- Auto-play and muted by default for optimal UX
- Embedded with minimal controls to reduce distraction

### 4. Shinkansen Info Component (`Shinkanseninfo.astro`)
- Embeds JR Central's official Shinkansen status iframe
- Responsive scaling to fit container width
- Dynamic height adjustment based on scale
- Displays operation information for all Shinkansen lines

**Technical Implementation:**
- Uses iframe embedding from `traininfo.jr-central.co.jp`
- JavaScript-based responsive scaling
- Event listeners for window resize

### 5. Layout System
- **Layout.astro**: Base HTML structure with meta tags
- **Header.astro**: Site branding and navigation
- **Footer.astro**: Copyright and safety disclaimer

## Data Flow

### External Content Integration

```
┌─────────────────┐
│  User Browser   │
└────────┬────────┘
         │
         ├─── Astro Static HTML (from Cloudflare Edge)
         │
         ├─── YouTube Live Streams
         │    └─── youtube.com/embed/[video-id]
         │         (5 concurrent streams)
         │
         └─── Shinkansen Status
              └─── traininfo.jr-central.co.jp
                   (embedded iframe)
```

### Build & Deployment Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Git Push    │────▶│  Wrangler    │────▶│  Cloudflare  │
│              │     │  Build       │     │  Pages       │
└──────────────┘     └──────────────┘     └──────────────┘
                            │
                            ├─── Astro Build
                            ├─── Tailwind CSS Processing
                            └─── Asset Optimization
```

## Configuration

### Astro Configuration (`astro.config.mjs`)
- Vite integration with Tailwind CSS plugin
- Cloudflare adapter for edge deployment
- SSR mode enabled

### Wrangler Configuration (`wrangler.jsonc`)
- Project name: `osakataxi`
- Compatibility date: `2025-12-11`
- Build output directory: `./dist`

## Performance Considerations

### Optimization Strategies
1. **Static Generation**: Most HTML is pre-rendered at build time
2. **Edge Deployment**: Content served from Cloudflare's edge network
3. **Lazy Loading**: iframes use `loading="lazy"` attribute
4. **Minimal JavaScript**: Only essential interactivity code is shipped
5. **Responsive Images**: Proper aspect ratios and responsive layouts

### Responsive Design
- Mobile-first approach with Tailwind CSS
- Breakpoints for tablet and desktop views
- Touch-friendly interface for mobile devices
- Scalable iframe content for various screen sizes

## Security Considerations

1. **Content Security**: All embedded content uses HTTPS
2. **Iframe Sandboxing**: External content properly isolated
3. **Referrer Policy**: Strict origin policy for external embeds
4. **No User Data**: Application does not collect or store user information

## Deployment

### Build Process
```bash
npm run build
```
Outputs production-ready files to `./dist/`

### Preview
```bash
npm run preview
```
Locally preview the production build

### Deployment to Cloudflare Pages
- Automated deployment via Wrangler
- Edge functions for SSR capabilities
- Global CDN distribution
- Automatic SSL/TLS certificates

## Future Considerations

### Potential Enhancements
1. **Real-time Updates**: WebSocket connections for live status updates
2. **Traffic API Integration**: Real-time traffic data overlay
3. **User Preferences**: Saved favorite locations
4. **PWA Features**: Offline support and home screen installation
5. **Multi-language Support**: English translation for international drivers
6. **Notification System**: Alerts for traffic incidents or route changes

### Scalability
- Cloudflare's edge network handles global scaling automatically
- Static content cached at edge for optimal performance
- External APIs (YouTube, JR Central) handle their own scaling

## Development Workflow

### Local Development
```bash
npm run dev
```
Starts development server at `http://localhost:4321`

### Code Organization
- Components are single-purpose and reusable
- Styles are component-scoped using Tailwind
- Layouts provide consistent page structure
- Pages define routes and compose components

## Dependencies Management

### Production Dependencies
- Core framework and build tools
- Cloudflare adapter for deployment
- Tailwind CSS for styling

### Development Dependencies
- Wrangler for Cloudflare development and deployment

### Update Strategy
- Regular security updates for dependencies
- Major version updates tested in development before deployment
- Astro framework kept current for performance and features

## Monitoring and Maintenance

### Recommended Practices
1. **External Service Monitoring**: Verify YouTube and JR Central services are accessible
2. **Build Checks**: Regular test builds to catch dependency issues
3. **Performance Monitoring**: Track Core Web Vitals and load times
4. **User Feedback**: Monitor for issues with live streams or embedded content

## Contact and Support

Maintainer: [@bachboy0](https://github.com/bachboy0)

For issues, feature requests, or contributions, please use the GitHub issue tracker.
