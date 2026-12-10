<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Portfolio repo guide

Single Next.js App Router site (Next 16, React 19, Tailwind v4). No tests, CI, monorepo, or codegen.

## Commands
- `npm run dev` — Turbopack dev server; also rewrites the managed block above, so keep it.
- `npm run build` / `npm run start`
- `npm run lint` — ESLint 9 flat config over the whole repo. One file: `npx eslint <path>`.
- Typecheck (no npm script): `npx tsc --noEmit`. On a fresh clone run `npm run dev` once (or `npx next typegen`) first — `next-env.d.ts` and `LayoutProps` route types are generated into gitignored `.next/`.

## Next 16 gotchas
- `cacheComponents: true` and `partialPrefetching: true` are enabled. Under Cache Components, `new Date()`, `Date.now()`, and `Math.random()` during prerender are build errors; `Footer` defers the year to `useEffect` for this reason. Read the matching `node_modules/next/dist/docs/` guide before adding framework APIs.
- Root layout uses the generated `LayoutProps<"/">` type. Head/metadata comes from the `metadata` export; don't add manual `<head>` tags.
- Tailwind runs through the `@tailwindcss/turbopack` loader configured in `next.config.ts`.

## Structure
- `app/page.tsx` only composes sections; `app/layout.tsx` adds Navbar/Footer.
- To add/reorder a section: create it in `components/sections/`, export it from `components/sections/index.ts`, then place it in `app/page.tsx`.
- Content changes belong in `data/`, not section components. Projects auto-sort featured-first; skills are grouped by `status` tiers.
- Shared UI lives in `components/ui/`; use `cn()` from `lib/utils.ts` for conditional/merged class names.
- `@/*` maps to the repo root.

## Styling conventions
- Tailwind v4 is CSS-first: there is no `tailwind.config.*`. Design tokens live in the `@theme` block in `app/globals.css` (`base`/`surface`/`muted`, `primary`/`secondary`/`ghost`, `lime`, `border`, `rounded-card`, `shadow-card`, animations). Add tokens there.
- Reuse existing utilities: `.section-container`, `.text-gradient`, `.bg-grid`, `.bg-radial-fade`.
- Server Components by default; add `"use client"` only for hooks/browser APIs (Navbar, Footer).
- Section pattern: `<section id="..." aria-labelledby="...">` wrapping a `.section-container`, using `SectionHeading`; keep ids in sync with Navbar links (`#about`, `#skills`, `#projects`, `#contact`).

## Known placeholders
- `app/layout.tsx` still has a placeholder `metadataBase` (`https://yourname.vercel.app`) and references `/og-image.png`, which is not in `public/`.
- The "Download Resume" button in `HeroSection` links to an external Google Doc; there is no resume file in `public/`.

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
