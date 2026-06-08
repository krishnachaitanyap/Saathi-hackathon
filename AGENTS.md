# AGENTS.md — Saathi

Instructions for any AI coding agent (GitHub Copilot coding agent, Copilot CLI, or IDE agent mode)
working on Saathi. Keep changes small, verified, and honest about trade-offs.

## What Saathi is
A voice-first storefront builder for Indian kirana shops. Owners speak in Hindi/Telugu/English;
customers order via a generated storefront (cart → checkout → WhatsApp/UPI/COD/card). See
`docs/05-architecture.md` for the full picture.

## Where the code is
- App root: `maata_src/maata/` (Next.js 15, App Router, TypeScript).
- Core logic: `maata_src/maata/lib/` — `store.ts` (in-memory + persisted state), `command.ts`
  (voice-command parser), `i18n.ts` (en/hi/te strings), `messages.ts`, `extract.ts`, `persist.ts`,
  `address.ts`, `payments/`, `voice/`.
- Routes & UI: `maata_src/maata/app/` (server + client components, API route handlers).

## Golden rules
1. **Three languages, always.** Any user-facing string must exist in `en`, `hi` and `te` in `lib/i18n.ts`.
   Never hardcode UI copy in components.
2. **Keyless-first.** Features must degrade gracefully without API keys (the demo runs with none).
   Follow the provider-ladder pattern: real provider when keys exist → keyless fallback otherwise
   (see Razorpay, Sarvam TTS, Mappls/OSM address).
3. **Server-authoritative.** Validate money, stock and serviceability on the server (API routes),
   never trust client totals.
4. **Persist after writes.** Any mutation to the store must be followed by `save()` (or rely on the
   2.5s autosave) so links/orders survive restarts.
5. **Honest trade-offs.** This is demo-grade in places (file persistence, demo auth, in-memory secrets).
   When you touch those, leave a clear comment and note the production upgrade — don't silently ship.

## Definition of done
- `npx tsc --noEmit` is clean (run from `maata_src/maata`).
- New user-facing copy is in all 3 languages.
- Server-side validation added for any money/stock/serviceability path.
- Behaviour verified (curl the API and/or drive the UI) — don't claim it works untested.
- A session log added under `Saathi-hackathon/session-logs/` using the template.

## Commands
```bash
cd maata_src/maata
npm install
npm run dev            # http://localhost:3000
npx tsc --noEmit       # typecheck (the project's gate)
```
Demo shop: `http://localhost:3000/s/demo-shop` · dashboard PIN `1234` · login `9999999999` / `demo1234`.

## Do not
- Don't add heavy dependencies for things solvable with the standard lib / Web APIs.
- Don't commit secrets. Per-merchant keys live in `.env` / the in-memory store, never in code or logs.
- Don't break the heuristic voice parser's existing language cases — add regression checks in the log.
