# Drink Cool — Animated Fruit Juice Website

Drink Cool is a Next.js concept website for a fruit juice brand. It combines animated product storytelling, interactive flavor discovery, a sample shopping cart, and 3D motion effects to demonstrate a modern beverage storefront.

**Live demo:** [cool-drink-pi.vercel.app](https://cool-drink-pi.vercel.app)

## Project context

This project explores how a beverage brand can turn browsing into a visual product experience. Instead of a conventional static catalog, the interface uses motion and 3D presentation to introduce juice bottles and flavors, guide visitors through brand content, and provide cart interactions. It is useful as a frontend showcase or as a starting point for a future juice-brand storefront; it is not a live commerce backend.

## Features

- Animated juice-bottle and flavor presentations
- Scroll-driven scenes, page transitions, and motion effects
- Interactive flavor selection, product browsing, and client-side cart state
- Responsive storefront components built with React
- Reusable animation utilities for reveals, parallax, smooth scrolling, and transitions

The cart is a frontend demonstration. Product availability, payment, order submission, and fulfillment are not connected to a live commerce service.

## Technology

- Next.js App Router, React, and TypeScript
- Three.js, React Three Fiber, and Drei for 3D scenes
- GSAP and Framer Motion for animation
- Tailwind CSS and custom CSS

## Run locally

Use Node.js and npm, then run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). To create and run a production build:

```bash
npm run build
npm start
```

## Project layout

- `src/app/` — Next.js routes and page layouts
- `src/components/` — storefront sections, navigation, and reusable UI
- `src/context/` — shared cart state
- `src/animations/`, `src/scenes/`, and `src/effects/` — motion and 3D behavior
- `public/` — static images, video, and other assets
- `docs/ASSET-MANIFEST.md` — project asset notes

## SEO and deployment

The page title, description, and social-sharing metadata are defined in `src/app/layout.tsx`. Keep them aligned with the live brand and page content. The deployed demo is linked above; configure canonical URLs, sitemap, and robots policy against the production domain when preparing a production launch. Metadata and README content can improve clarity and crawlability but cannot guarantee Google indexing or search position.

## License

No license file is currently provided. Ask the repository owner before reusing project assets or code.
