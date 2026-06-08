# Copilot instructions — Saathi

Repo-wide custom instructions. GitHub Copilot reads this file on **every** chat and agent request.
Keep it short, declarative, and stable. (Path-specific detail lives in `.github/instructions/`.)

## Project
Saathi is a **voice-first commerce platform for Indian kirana shops**. A shopkeeper speaks ~60s in
**Hindi / Telugu / English** and gets a live storefront: WhatsApp ordering, UPI + Cash-on-Delivery +
card (Razorpay), credit ledger (khata), inventory, a voice/click dashboard, structured delivery
addresses, and a serviceable-area geo-fence.

## Stack
- **Next.js 15 (App Router) + TypeScript**, React server & client components.
- State: in-memory store on `globalThis` + **file persistence** (`.data/saathi.json`, autosaved).
- Voice: **Sarvam AI** STT/TTS (codes `en-IN` / `hi-IN` / `te-IN`); browser SpeechSynthesis fallback.
- Command parsing: **heuristic per-language parser** in `lib/command.ts`, with an optional LLM path.
- Payments: **Razorpay** payment links (per-merchant keys) + keyless UPI deep-links/QR + `wa.me`.
- Address: **Mappls (MapmyIndia)** autocomplete with a **keyless OpenStreetMap (Photon)** fallback.
- PWA: manifest + generated icons; responsive, mobile-first.

## Conventions (follow these)
- **i18n is mandatory.** Every user-facing string lives in `lib/i18n.ts` as `en`/`hi`/`te`. Use the
  typed accessors (`t()`, `wz()`, `dash()`, `asst()`). Never inline copy in a component.
- **Provider ladder / keyless-first.** Real provider when env keys exist, else a keyless fallback, else
  a clear "not configured" state. The demo must run with **zero** keys.
- **Server-authoritative validation.** Compute totals, check stock and check serviceability in the
  API route (`app/api/**`), not the client.
- **Persist writes.** Call `save()` from `lib/persist.ts` after mutating the store (or rely on autosave).
- **TypeScript clean.** `npx tsc --noEmit` (from `maata_src/maata`) is the gate — keep it green.
- **Comments explain *why*.** Especially around demo-grade shortcuts and the production upgrade path.

## Voice-command parser rules (`lib/command.ts`)
- It is **per-language** (`CFG[lang]`) and heuristic. When adding a command:
  - Add native + transliterated trigger words for all three languages.
  - Strip punctuation and currency symbols before extracting names (`cleanTokens`).
  - For "add item / set price", the product name is the text **before** the price (`nameBeforePrice`).
  - Price is **optional** when adding an item (owner can set it later).
- Always add a regression note to the session log when you change the parser.

## Style
- Small, focused diffs. Prefer editing existing files over adding new ones.
- Indian commerce context: ₹ amounts, COD is first-class, WhatsApp is the default channel.
- Be honest in PR/chat summaries about what's verified vs. assumed, and demo-grade vs. production.

## Definition of done
TypeScript clean · strings in all 3 languages · server-side validation for money/stock/serviceability ·
behaviour actually verified · a session log committed under `Saathi-hackathon/session-logs/`.
