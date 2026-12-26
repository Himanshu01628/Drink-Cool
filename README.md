# Drink Cool — Animated Fruit Juice Website

Drink Cool is a Next.js concept website for a fruit juice brand. It combines animated product storytelling, interactive flavor discovery, a sample shopping cart, and 3D motion effects to demonstrate a modern beverage storefront.

## Features

- Animated juice-bottle and flavor presentations
- Scroll-driven scenes, page transitions, and motion effects
- Interactive product browsing and cart state
- Responsive storefront components built with React

This repository contains a website prototype; product availability, checkout, and fulfillment are not connected to a live commerce service.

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
- `src/components/` — storefront, navigation, and reusable UI
- `src/animations/`, `src/scenes/`, and `src/effects/` — motion and 3D behavior
- `public/` — static images, video, and other assets
- `docs/ASSET-MANIFEST.md` — project asset notes

## SEO and deployment

The page title and description are defined in `src/app/layout.tsx`. Update them to match the deployed brand and page content before launch. Configure a real canonical domain, sitemap, and robots policy only after the production URL is known; this repository does not guarantee Google indexing or search position.

## License

No license file is currently provided. Ask the repository owner before reusing project assets or code.
