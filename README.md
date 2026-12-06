# Shadhad Shereef — Interactive WebGL Portfolio

Motion-first developer portfolio for **Shadhad Shereef** ([shadhadshereef.in](https://shadhadshereef.in)), built with **Astro 5**, **Tailwind CSS v4**, **TypeScript**, and **OGL (WebGL)**.

The home page presents projects as an interactive WebGL strip of image slices with bulge and velocity skew shaders. Selecting a slice transitions smoothly into a themed preview card and expands seamlessly into the project case study while keeping the WebGL canvas and animation loop alive across navigation.

---

## Featured Projects

| # | Project | Category | Year | Slides |
| --- | --- | --- | --- | --- |
| 01 | **Ealzo** (`ealzo`) | Healthcare Platform | 2025 | 7 |
| 02 | **OrthoBOT_X** (`orthobotx`) | E-commerce & MedTech | 2025 | 5 |
| 03 | **Know My Build** (`know-my-build`) | Estimating Platform | 2025 | 6 |
| 04 | **Fins & Flavours** (`fins-and-flavours`) | E-commerce & Cold Chain | 2026 | 7 |
| 05 | **Eat To Fit** (`eat-to-fit`) | Food & Meal Plan Storefront | 2026 | 3 |
| 06 | **Konnect24** (`konnect24`) | SaaS Vendor Dashboard | 2026 | 5 |
| 07 | **Go By Plan** (`gobyplan`) | Activity & Adventure Booking | 2026 | 6 |
| 08 | **Voyaj** (`voyaj`) | Travel & Visa Platform | 2026 | 8 |
| 09 | **XFitness** (`xfitness`) | E-Commerce Storefront | 2025 | 5 |
| 10 | **Zakir Real Estate** (`zakir-real-estate`) | Real Estate Portal | 2025 | 5 |
| 11 | **TIEBISS NFC** (`tiebiss-nfc`) | SaaS & NFC Product | 2025 | 4 |
| 12 | **Prime MLM** (`prime-mlm`) | Enterprise Application | 2025 | 1 *(blank black cover)* |

---

## Quick Start

```bash
npm install
npm run dev            # Start local dev server (http://localhost:4321)
npm test               # Run Vitest unit tests (math, easing, GL layout)
npm run build          # Run astro check + production static build to dist/
npm run build:fast     # Build without typecheck
npm run preview        # Preview production build
npm run verify         # Capture state screenshots via Playwright -> ./screenshots
```

---

## Tech Stack

- **Framework:** Astro `5.18` with `<ClientRouter />` persistent transitions
- **3D / Shaders:** `ogl` (`1.0.11`) custom WebGL plane slices with GLSL vertex bulge/skew and fragment grey → color → duotone shaders
- **Styling & Typography:** Tailwind CSS v4 (`@tailwindcss/vite`), self-hosted `@fontsource-variable/league-gothic` & `@fontsource-variable/inter-tight`
- **Media Pipeline:** `sharp` & Playwright showcase rendering (`1600×1000` WebP full-res slides + `160×100` WebP thumbnails)
- **Testing & Verification:** Vitest (`vitest run`) and Playwright verification script

---

## Editing Content

| What | Where |
| --- | --- |
| Profile, bio, tagline, socials, CV, experience, skills, education, clients | `src/data/site.ts` |
| Project entries (metadata, hex palette, cover & image list) | `src/content/projects/*.json` |
| Content collection Zod validation schema | `src/content.config.ts` |
| Showcase WebP images & thumbnails | `public/images/projects/<slug>/` |
| Motion durations, easings, sizes, ruler geometry | `src/scripts/config.ts` |
| Theme tokens, fonts & responsive layout rules | `src/styles/global.css` |

### Project Asset Rules

- Every project JSON validates against `src/content.config.ts` (`color` and `textColor` must be 6-digit `#RRGGBB` hex values).
- `cover` must match the first item in `images` so the WebGL preview plane hands off cleanly to the DOM `<img>` on `/[slug]`.
- Showcase slides use `1600×1000` (`16:10`) WebP images in `public/images/projects/<slug>/` alongside `160×100` WebP thumbnails in `public/images/projects/<slug>/thumbs/`.
- Single-image projects (such as `12-prime-mlm.json`) automatically omit the side thumbnail switcher on the detail view.

---

## Architecture Overview

```text
src/
  content/projects/    JSON definitions for projects 01–12
  data/site.ts         Portfolio owner info, experience, skills, and links
  layouts/Base.astro   Shared shell, persistent canvas/chrome, client state hydration
  pages/
    index.astro        WebGL horizontal slice strip & project preview view
    about.astro        Bio, experience timeline, grouped skills & education
    [slug].astro       Project showcase view with vertical wipe transitions
  scripts/
    app.ts             Boot sequence, single RAF loop, View Transition lifecycle
    config.ts          Tunable layout & animation constants synced to CSS variables
    motion/            raf loop, damping helpers, easing curves, tween engine
    gl/                OGL renderer, camera/rect layout math, slice meshes, GLSL shaders
    input/wheel.ts     Normalized wheel, touch swipe, and mouse drag input
    pages/             Page-specific reveal, thumbnail, and scramble controllers
    ui/                Text splitting, line/char reveals, corner links, ruler, loader
```

### Notable Implementation Details

- **State Machine:** Tweens normalized progress values between `gallery ⇄ preview → project` and `any ⇄ about` while keeping the WebGL canvas mounted via `transition:persist`.
- **Responsive Mobile (`< 768px`):** Keeps horizontal slice scrolling with touch vertical/horizontal swipe support and flows project thumbnails horizontally.
- **Accessibility & Fallback:** Respects `prefers-reduced-motion` (disabling bulge, skew, and offsets in favor of smooth opacity fades) and exposes plain accessible project links when WebGL is unavailable.
- **Scene Debug Helper:** Run `window.__portfolio()` in browser DevTools for live scene state and FPS diagnostics.
