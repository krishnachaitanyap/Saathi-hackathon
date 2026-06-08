# Session 03 · Persistence, brand logos & share sheet

> _Backfilled from the build history._

- **Date:** 2026-06-07
- **Goal:** Stop generated links from dying on restart; replace emoji with real brand logos; add a
  multi-channel share sheet.

## Copilot setup
- **Surface / mode:** Agent
- **Tools / MCP:** codebase, editFiles, runCommands, fetch (logo paths), browser/preview
- **Prompts:** `/add-feature "file persistence"`, `/add-feature "share sheet"`

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/persist.ts` | `load()/save()/startAutosave()` → `.data/saathi.json` | Links/orders survive restarts |
| `instrumentation.ts` | load store on boot + start autosave | Durable by default |
| `app/api/build` | `save()` immediately on shop creation | Fresh links never lost |
| `app/_components/brandicons.tsx` | official SVG logos (WhatsApp/Telegram/FB/X, Razorpay/PhonePe/Paytm) | "proper latest logos" |
| `app/_components/share.tsx` | share modal: 6 channels + copy link + QR + native share | Share catalog popup |
| `lib/store.ts` | slug alias map (legacy demo link → demo-shop) | Old shared link kept working |

## Verification
- `npx tsc --noEmit` → clean
- Created a shop, **restarted the server**, confirmed `/s/demo-shop` still 200 with full data.
- Screenshotted the share sheet + brand logos.

## Decisions & trade-offs
- **File persistence** (single JSON) is demo-grade; production = a real DB (interface isolated in `store.ts`).
- Logo paths pulled from simple-icons; rendered inline as SVG (no broken-image risk).
- Caught an **autosave race** (old server re-wrote the file after wipe): always *stop server → wipe → start*.

## Copilot reflection
- **Worked well:** fetching exact logo path data and wiring inline SVGs.
- **Needed steering:** the persistence load order (boot hook must mutate the *existing* globalThis maps,
  not replace them) — required explicit reasoning.

## Follow-ups
- [x] Cart + checkout → Session 04
