# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — Vite dev server
- `npm run build` — `tsc -b && vite build` (type-checks first; type errors fail the build)
- `npm run lint` — ESLint (flat config in `eslint.config.js`)
- `npm run preview` — serve the production build

There is no test framework configured.

## Architecture

Single-page personal portfolio: React 19 + TypeScript + Vite, styled with Tailwind CSS v4 (via `@tailwindcss/vite`; `src/index.css` is just `@import "tailwindcss"`, so styling is utility classes inline in JSX). Animation uses `framer-motion`/`motion`; icons come from `lucide-react` and `react-icons`.

- `src/App.tsx` renders every section in one scroll: `Background` (fixed canvas particle animation), `Navbar`, then `Home`, `About`, `Skills`, `Projects`, `Experience`, `Contact` from `src/components/`.
- Navigation is anchor-based, not a router. Each section component has a `<section id="...">` (`home`, `about`, `skills`, `projects`, `experience`, `contact`). `Navbar` holds a `navItems` list of `#id` hrefs and uses an `IntersectionObserver` over `section[id]` to highlight the active link. Adding or renaming a section means keeping the section `id`, the `navItems` entry and the `App.tsx` render order in sync.
- Content (skills, projects, experience, contact links) is hardcoded as data arrays inside each component rather than loaded from a data file or API.
- The resume is a static file at `public/resume.pdf`, linked as `/resume.pdf` from `Home.tsx` and `Contact.tsx`. Update the file in place to refresh the resume.
- Images and logos live in `src/assets/` (imported by components); `public/` holds files served as-is.
- Vite defines an `@` alias for `./src`, but existing components use relative imports (with explicit `.tsx` extensions in `App.tsx`).
- Visual theme is dark with cyan accents (cyan-400/500/600); keep new UI consistent with that.
