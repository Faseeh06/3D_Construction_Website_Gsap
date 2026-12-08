# 3D Construction Website

An animated landing page for a construction company, built with Next.js, GSAP and Framer Motion. It has a preloader, smooth scroll-driven animations, a curved slide-in navigation menu and a dark/light theme toggle.

## Features

- **Preloader** animated with Framer Motion before the page appears.
- **Scroll animations** powered by GSAP.
- **Curved navigation menu** with magnetic, rounded buttons.
- **Dark and light themes**, saved to `localStorage`.
- **Page sections:** Landing, Expertise, Services, Feedback, FAQ, Contact and Footer.

## Tech stack

| Area       | Tools                                  |
| ---------- | -------------------------------------- |
| Framework  | Next.js 14 (App Router), React 18      |
| Animation  | GSAP, Framer Motion                    |
| Styling    | Tailwind CSS 4, Sass (CSS Modules)     |
| Deployment | Vercel                                 |

## Getting started

Requirements: Node.js 18 or newer and npm 8 or newer.

```bash
git clone https://github.com/Faseeh06/3D_Construction_Website_Gsap.git
cd 3D_Construction_Website_Gsap
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command         | Description                                     |
| --------------- | ----------------------------------------------- |
| `npm run dev`   | Start the development server.                   |
| `npm run build` | Build the app for production.                   |
| `npm run start` | Serve the production build.                     |
| `npm run lint`  | Run ESLint.                                     |
| `npm run clean` | Delete `node_modules` and the lockfile, then reinstall. |

## Project structure

```
src/
├── app/                # App Router entry: layout.jsx, page.jsx, globals.css
├── common/             # Reusable UI: Magnetic, RoundedButton
└── components/
    ├── header/         # Header, nav menu (Curve, Link) and ThemeProvider
    ├── Preloader/
    ├── landing/
    ├── ExpertiseSection/
    ├── ServicesSection/
    ├── FeedbackSection/
    ├── FAQSection/
    ├── ContactSection/
    └── Footer/
```

Each component folder holds a `page.jsx` (or `index.jsx`) and a `style.module.scss`. Some also have an `animation.js` with their GSAP or Framer Motion animations.

## Deployment

The project is set up for [Vercel](https://vercel.com). Build settings are in `vercel.json` and npm settings are in `.npmrc`. Import the repository in Vercel to deploy it.
