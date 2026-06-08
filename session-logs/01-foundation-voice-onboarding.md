# Session 01 · Foundation — voice onboarding & trilingual base

> _Backfilled from the build history. Going forward, log live with `/log-copilot-session`._

- **Date:** 2026-06-06
- **Goal:** Pivot to the voice-first concept and ship the core: speak ~60s → live storefront, in en/hi/te.

## Copilot setup
- **Surface / mode:** Agent
- **Chat mode:** Saathi Builder
- **Tools / MCP:** codebase, editFiles, runCommands, preview/browser
- **Prompts:** `/add-feature "voice onboarding → storefront"`

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/i18n.ts` | `Lang=en/hi/te`, Sarvam codes, typed string sets + `t()` | Trilingual from day one |
| `lib/extract.ts` | transcript → shop profile (LLM + per-language heuristic) | Turn speech into structured data |
| `lib/voice/sarvam.ts` | `transcribe()` / `synthesize()` / `sarvamConfigured()` | STT/TTS, keyless fallback |
| `app/_components/useVoice.ts` | VAD hands-free auto-stop (silence/maxMs/noSpeech) | "Siri-like", no tap-to-stop |
| `app/_components/speak.ts` | native TTS → Sarvam fallback, cached | Intelligent engine selection |
| `app/s/[slug]/page.tsx` + `view.tsx` | generated storefront | The output of onboarding |

## Verification
- `npx tsc --noEmit` → clean
- Drove onboarding in the preview; storefront rendered with extracted items/prices.

## Decisions & trade-offs
- **Guided voice wizard + owner-set PIN** for onboarding (vs. free-form) — simpler, more reliable.
- **Keyless-first**: works with no Sarvam key (browser STT/TTS) — demo always runs.

## Copilot reflection
- **Worked well:** scaffolding the i18n string sets and route structure fast.
- **Needed steering:** had to insist on trilingual strings up front rather than English-first.

## Follow-ups
- [x] Multi-capability commerce layer → Session 02
