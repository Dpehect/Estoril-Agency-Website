# Estoril-Agency-Website
Live at https://estoril-agency-website.vercel.app/
Estoril Agency Website is a React and Vite based creative agency interface for presenting a digital studio with cinematic motion, strong visual hierarchy, and a focused contact surface.

## Technical Overview

- Frontend runtime: React 19 with Vite 7.
- Styling model: Tailwind CSS 4 utility classes with project-level theme tokens in `src/index.css`.
- Motion layer: GSAP with `ScrollTrigger` for hero reveal and parallax behavior.
- Interaction layer: Lenis smooth scrolling and a custom cursor component.
- Component structure: page composition is handled in `src/App.jsx`, while visual sections live under `src/sections`.
- Static assets: public assets are served from `public`, with external hero imagery loaded directly in the hero section.

## Application Structure

- `src/sections/Hero.jsx`: first viewport composition, background image, entrance animation, parallax container, and Estoril Agency label.
- `src/sections/About.jsx`: agency positioning content and supporting section layout.
- `src/sections/Work.jsx`: selected work presentation and animated project surface.
- `src/sections/Experimental.jsx`: visual experiment section for the more immersive agency feel.
- `src/sections/Footer.jsx`: contact information, legal line, and footer navigation labels.
- `src/components/SmoothScroll.jsx`: Lenis integration wrapper for smooth page movement.
- `src/components/CustomCursor.jsx`: custom pointer behavior used across interactive elements.

## Brand Content

The current visible brand layer uses Estoril Agency in the hero area and Softbridge Solutions in the footer copyright line. Contact information is centralized in the footer:

- Email: `creative@estorilagency.com`
- Phone: `+351 21 900 2026`
- Copyright: `(c) 2026 SOFTBRIDGE SOLUTIONS. ALL RIGHTS RESERVED.`

## Deployment Notes

The project includes `vercel.json` for Vercel deployment. It defines the production output directory and an SPA fallback so direct URL refreshes resolve through the app shell.

## Project Intent

The site is intended as a premium creative agency web presence: visually expressive, animation-forward, and simple to adapt for brand, copy, and contact updates without changing the core page architecture.
