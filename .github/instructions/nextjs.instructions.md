---
description: Next.js 15 App Router + TypeScript conventions for Saathi
applyTo: "maata_src/maata/app/**/*.{ts,tsx},maata_src/maata/lib/**/*.ts"
---

# Next.js / TypeScript conventions

- **App Router only.** Routes live under `app/`. Server components by default; add `"use client"`
  only when you need state, effects, or browser APIs.
- **API routes** are `app/api/**/route.ts` with `export const runtime = "nodejs"`. Return
  `NextResponse.json(...)` with correct status codes (`400` bad input, `401` locked/PIN, `404` missing,
  `409` stock conflict, `422` not serviceable).
- **Validation is server-side.** Never trust client-supplied totals/quantities. Re-derive money,
  stock and serviceability from the store in the route handler.
- **The store** (`lib/store.ts`) is the single source of truth, kept on `globalThis` and persisted to
  `.data/saathi.json`. After any mutation call `save()` from `lib/persist.ts`.
- **PIN-gated owner endpoints** must call `checkPin(shop, pin)` and return `401 { error: "locked" }`.
- **No new heavy deps** without justification — prefer the standard lib and Web APIs.
- **Typecheck gate:** run `npx tsc --noEmit` from `maata_src/maata`. If `.next/types/*` shows stale
  duplicate-identifier errors (iCloud "file 2.ts" copies), delete them and re-run.
- **Client image handling:** product photos are resized client-side to ~480px JPEG data URLs (demo);
  the production path is object storage (S3/Cloudinary) — keep that boundary clear.

## Patterns to reuse
- Provider ladder: see `lib/payments/razorpay.ts` (env keys → mock) and `lib/address.ts` (Mappls → OSM).
- Persistence: `instrumentation.ts` loads on boot; `lib/persist.ts` autosaves every 2.5s.
- Serviceability gate: `checkServiceable(shop, {city, lat, lng})` (radius OR city list).
