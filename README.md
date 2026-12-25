# Meridian One — “The Blue Room”

A production-minded landing page for the Meridian One concept phone. One continuous Signal Blue cyclorama holds a readable, scroll-driven 3D phone, followed by the plain-spoken product story, finishes, specifications, FAQ, reservation form and legal pages.

## Stack

- Next.js 16 (App Router, Turbopack, `cacheComponents`) with React 19 and TypeScript
- Tailwind CSS 4 with brand tokens in `src/app/globals.css`
- React Three Fiber, Drei and Three.js for the procedural 3D phone (no external model or image assets)
- Motion for scroll-linked stage choreography and in-view reveals
- Zustand for the shared finish / pause state
- `next/font` for Anybody (display) and Instrument Sans (body)

## Run it

```bash
npm run dev      # http://localhost:3000
npm run build
npm run start
npm run lint
```

## How the page works

- **Stage** (`src/components/stage/stage.tsx`): a 500svh track with a sticky viewport. Scroll progress drives the wordmark, five copy chapters and the 3D camera rig (`src/components/stage/phone-scene.tsx`). The phone model is built procedurally in `phone-model.tsx`; finish colours lerp in place.
- **Performance path**: a static SVG poster (`public/poster-phone.svg`) paints first and stays visible until the canvas reports ready. The 3D bundle is loaded client-side only, after the main thread goes idle, and its frameloop pauses when the stage leaves the viewport. `prefers-reduced-motion` and missing WebGL keep the poster, hide the 3D-only Pause control, and keep the finish picker fully usable.
- **Layout modes**: wide landscape viewports (≥768px wide and at least square) float copy over the studio; narrower or portrait viewports put copy in a solid Signal band above the phone, with controls anchored to the bottom.
- **Shared state** (`src/lib/store.ts`): finish chosen in the stage is reflected in the finishes section, the reservation form and the success message.
- **Content** lives in `src/lib/product.ts`.
- **Reservations**: `POST /api/reserve` validates email and finish, silently accepts honeypot submissions (`company` field), and stores records through `src/lib/reservations.ts`. Until PostgreSQL is connected, this is a prototype JSON store in a gitignored `.data/reservations.json`; requests are validated and writes are serialised in-process. No personal data is logged.
- **Legal**: `/privacy` and `/terms`.

## QA scripts (dev only)

These use `playwright-core` with the system Chrome at `C:/Program Files/Google/Chrome/Application/chrome.exe`. Start the dev server first, set `SHOT_DIR` to a folder for screenshots, and optionally `BASE_URL`.

```bash
node scripts/screenshots.mjs desktop   # stage at scroll fractions
node scripts/screenshots.mjs mobile
node scripts/finishes.mjs desktop      # all four finishes on the 3D phone
node scripts/qa.mjs desktop            # lower sections, form flow, overflow checks (cleans .data)
node scripts/qa.mjs mobile
node scripts/responsive.mjs            # extra viewports, reduced-motion, legal pages
node scripts/og.mjs                    # re-render public/og.png (1200×630)
```

Headless Chrome uses SwiftShader in these scripts; `THREE.Clock` deprecation and SwiftShader `ReadPixels` messages are renderer noise, not page errors.

## Not yet connected

- **Database**: no PostgreSQL instance or `.env` exists yet. When a database is chosen, initialise Prisma 8 (pinned `8.0.1`), replace the prototype store in `src/lib/reservations.ts` with a reservation model, and keep `DATABASE_URL` only in gitignored `.env`.
- **Analytics / monitoring**: GA4 or Plausible and Sentry are planned, not installed.
- **Site URL**: set `NEXT_PUBLIC_SITE_URL` in the hosting environment so Open Graph and canonical URLs resolve to the production domain.
