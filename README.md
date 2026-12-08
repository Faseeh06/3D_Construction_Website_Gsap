<div align="center">

# 3D Construction Website

An animated landing page for a construction and renovation company, built with Next.js, GSAP and Framer Motion.

[![Live demo](https://img.shields.io/badge/Live%20demo-construction--gaps.vercel.app-000?style=for-the-badge&logo=vercel)](https://construction-gaps.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-14-000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=000)
![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?logo=greensock&logoColor=000)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-11-0055FF?logo=framer)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=fff)
![Sass](https://img.shields.io/badge/Sass-CSS%20Modules-CC6699?logo=sass&logoColor=fff)

![Hero section](docs/screenshots/hero.jpg)

</div>

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [How the animations work](#how-the-animations-work)
- [Customizing content](#customizing-content)
- [Deployment](#deployment)

## Features

- **Preloader:** a Framer Motion intro plays before the page appears.
- **Curved slide-in menu:** after you scroll past the hero, a floating menu button appears. It opens a full-height menu with an SVG curve edge.
- **Magnetic buttons:** buttons follow the cursor with an elastic GSAP effect.
- **Dark and light themes:** a toggle in the header switches themes. Your choice is saved in `localStorage`.
- **Responsive layout:** sections reflow for mobile screens.
- **Page sections:** Hero, Expertise, Services, Reviews, FAQ, Contact and Footer.

## Screenshots

### Expertise

![Expertise section](docs/screenshots/expertise.jpg)

### Services: dark and light themes

| Dark | Light |
| ---- | ----- |
| ![Services, dark theme](docs/screenshots/services-dark.jpg) | ![Services, light theme](docs/screenshots/services-light.jpg) |

### Navigation menu

![Open navigation menu](docs/screenshots/menu.jpg)

### Reviews

![Reviews section](docs/screenshots/reviews.jpg)

### FAQ

![FAQ section](docs/screenshots/faq.jpg)

### Contact and footer

| Contact | Footer |
| ------- | ------ |
| ![Contact section](docs/screenshots/contact.jpg) | ![Footer](docs/screenshots/footer.jpg) |

### Mobile

<img src="docs/screenshots/mobile.jpg" alt="Mobile view of the hero section" width="300">

## Tech stack

| Area       | Tools                                          |
| ---------- | ---------------------------------------------- |
| Framework  | Next.js 14 (App Router), React 18              |
| Animation  | GSAP 3 (ScrollTrigger, `quickTo`), Framer Motion 11 |
| Styling    | Tailwind CSS 4, Sass (CSS Modules)             |
| Linting    | ESLint (`eslint-config-next`)                  |
| Deployment | Vercel                                         |

## Getting started

### Requirements

- Node.js 18 or newer
- npm 8 or newer

### Install and run

```bash
git clone https://github.com/Faseeh06/3D_Construction_Website_Gsap.git
cd 3D_Construction_Website_Gsap
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production build

```bash
npm run build
npm run start
```

## Scripts

| Command         | Description                                             |
| --------------- | ------------------------------------------------------- |
| `npm run dev`   | Start the development server on port 3000.              |
| `npm run build` | Build the app for production.                           |
| `npm run start` | Serve the production build.                             |
| `npm run lint`  | Run ESLint.                                             |
| `npm run clean` | Delete `node_modules` and the lockfile, then reinstall. |

## Project structure

```
.
├── docs/screenshots/       # Images used in this README
├── public/
│   ├── data/               # Company copy (services, stats, CTA text)
│   ├── fonts/              # Custom fonts
│   ├── images/             # Logos, hero and section images
│   ├── random/             # Gallery images
│   └── videos/             # Landing video
└── src/
    ├── app/                # App Router: layout.jsx, page.jsx, globals.css
    ├── common/             # Reusable UI: Magnetic, RoundedButton
    └── components/
        ├── header/         # Header, ThemeProvider, nav menu (Curve, Link)
        ├── Preloader/
        ├── landing/        # Hero section
        ├── ExpertiseSection/
        ├── ServicesSection/
        ├── FeedbackSection/ # Reviews
        ├── FAQSection/
        ├── ContactSection/
        └── Footer/
```

Each component folder holds a `page.jsx` (or `index.jsx`) and a `style.module.scss`. Some folders also have an `animation.js` file with Framer Motion variants.

The page order is set in [`src/app/page.jsx`](src/app/page.jsx).

## How the animations work

| Effect             | Where                                   | How                                                                 |
| ------------------ | --------------------------------------- | ------------------------------------------------------------------- |
| Preloader          | `components/Preloader`                  | Framer Motion, wrapped in `AnimatePresence`. It hides after 2.5 s.  |
| Floating menu button | `components/header/page.jsx`          | GSAP ScrollTrigger scales the button in after one screen of scroll. |
| Curved menu        | `components/header/nav`                 | Framer Motion animates the menu panel and its SVG curve path.       |
| Magnetic hover     | `common/Magnetic`                       | `gsap.quickTo` with an `elastic.out` ease.                          |
| Theme switch       | `components/header/ThemeProvider.jsx`   | Adds or removes the `light` class on `<html>`.                      |

## Customizing content

- **Text:** edit the JSX in each section under `src/components/`. Reference copy for services, stats and calls to action is in `public/data/`.
- **Images and video:** replace the files in `public/images/` and `public/videos/`, keeping the same names.
- **Colors:** each section has its own `style.module.scss`. Light-theme styles use the `.light` class on `<html>`.
- **Site title and description:** edit `metadata` in [`src/app/layout.jsx`](src/app/layout.jsx).

## Deployment

The site is deployed on Vercel at [construction-gaps.vercel.app](https://construction-gaps.vercel.app).

To deploy your own copy:

1. Push the repository to GitHub.
2. Import it at [vercel.com/new](https://vercel.com/new).
3. Deploy. Vercel uses the settings in `vercel.json`: `npm ci` to install and `npm run build` to build.

npm network settings for the build are in `.npmrc`.
