# Zloty Bochen Bakery

A fictional bakery website built with Next.js, TypeScript, Prisma, SQLite, Tailwind CSS, and a 3D cake configurator.

## Requirements

- Node.js 20+
- npm

## Setup

```bash
npm install
copy .env.example .env
npm run db:push
npm run db:seed
npm run dev
```

Open `http://localhost:3000`.

## Scripts

```bash
npm run dev      # local development
npm run build    # production build
npm run start    # run the production build
npm run lint     # lint the code
npm run db:push  # create/update the local SQLite database
npm run db:seed  # add starter bakery data
```

## Environment

The app uses SQLite through Prisma. For local development:

```env
DATABASE_URL="file:./dev.db"
```

The generated database file is ignored by git.

## Main Folders

```text
src/      Next.js app, API routes, components, and local data fallback
prisma/   Prisma schema and seed script
```

## Production

```bash
npm install
npm run db:push
npm run db:seed
npm run build
npm run start
```

For deployment, use a Node-capable host such as Vercel, Render, Railway, or a VPS.

### Why not GitHub Pages

This app cannot run on GitHub Pages. Pages serves static files only, while the
project needs a Node server: `/api/flavors`, `/api/locations` and `/api/orders`
are server routes and orders are written to SQLite through Prisma. A static
export (`output: "export"`) would drop the cake configurator entirely.

GitHub Pages was nevertheless set as the deploy target, so every push to
`master` started a Jekyll build that failed on `assets/css/style.scss` — a file
that does not exist here, because Jekyll was trying to process a Next.js
project. That deploy target has been removed. Builds are verified by
`.github/workflows/ci.yml` instead: install → Prisma client → `lint` →
`tsc --noEmit` → `next build`.

