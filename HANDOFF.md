# Personal Site Handoff

## Project

- Purpose: Personal developer website / GitHub User Pages repository.
- Repository: `easonblue960108-collab/easonblue960108-collab.github.io`
- Local root: `C:\Users\dualgg\Desktop\GH`

## Current Goal

Build a clean personal developer website using the approved `H — Engineer's Workbench / Open Source Lab` direction.

## Current Phase

`H Design System implemented — pending Human Acceptance`

## H Design System Candidate

- Starting baseline: `main` at `d11406aae13b865421fb1b80366ae0cfdf031fad`; working tree was clean and staging was empty.
- Document language: `zh-TW`.
- Visual foundation: dark navy-black palette, system and monospace typography, restrained cyan accent, compact radii, understated borders, responsive layout tokens, subtle engineering grid, and localized static glow.
- Reusable primitives: `SectionHeader`, `StatusBadge`, `ProjectRow`, `PrincipleRow`, and decorative `GitBranch`.
- Preview: `src/pages/index.astro` is a bounded design-system preview with explicitly temporary data; it is not the final homepage.
- Motion: restrained transitions, one-time Git branch reveal, and `prefers-reduced-motion` support.
- Validation: `npm run build` passed; responsive browser checks at 375, 430, 768, 1024, and 1440 px found no horizontal overflow; desktop and mobile render evidence inspected; keyboard focus visible; browser console had no warnings or errors.
- Changed-file scope: `HANDOFF.md`, `src/pages/index.astro`, `src/styles/global.css`, and `src/components/*`.
- Deployment: NOT configured or performed.

## Website Identity

The site is intended to present:

- personal developer identity
- KaiCore
- Word Master
- Development Principles
- GitHub / selected public contact links

Unknown personal information must not be invented.

## Approved Design Direction

- dark and minimal
- developer / Git / IDE inspired
- restrained terminal elements
- Projects-first information hierarchy
- Development Principles prominent
- KaiCore and Word Master as featured projects
- responsive and accessible
- restrained microinteraction

Avoid résumé-template or SaaS landing-page appearance, neon cyberpunk, excessive animation, heavy gradients, fake metrics, skill percentages, giant rounded-card UI, and full-screen terminal gimmicks.

## Technical Direction

- Astro static site
- native CSS
- no React / Next.js / Tailwind unless future repository evidence and explicit authority justify them
- no backend

Still subject to future implementation authority:

- minimal JavaScript, if needed
- GitHub Pages deployment
- GitHub Actions

## Development Rules

Follow canonical KC. Additionally:

- do not invent personal information
- do not invent stars, users, downloads, customers, revenue, testimonials, or partnerships
- omit unknown production content instead of visibly rendering placeholder text
- preserve repository truth over stale HANDOFF text
- do not push without explicit authorization
- framework and deployment changes require explicit task authority
- Human Acceptance, commit, delivery, and push remain separate

## Current Git Baseline

- Branch: `main`
- HEAD: `d11406aae13b865421fb1b80366ae0cfdf031fad`
- Expected implementation state: bounded unstaged H Design System changes; staging remains empty.

## Human Acceptance

`PENDING`

## Next Bounded Task

`Homepage Implementation`

Do not begin it automatically.
