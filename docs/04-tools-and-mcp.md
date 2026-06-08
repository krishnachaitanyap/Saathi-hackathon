# 04 · Tools & MCP

The tools Copilot uses to build and verify Saathi.

## Built-in Copilot tools (in Agent mode)
- **codebase / search** — semantic + text search across the repo.
- **editFiles** — create/modify files.
- **runCommands** — run terminal commands (`npm`, `npx tsc`, `curl`, `npm run dev`).
- **runTests** — execute the test runner (when tests exist).
- **fetch** — read external URLs/docs.
- **githubRepo** — issues/PRs/repo metadata.

## MCP servers (`.vscode/mcp.json`)
Model Context Protocol servers extend the agent with real capabilities. Secrets are supplied via
`inputs` prompts, never hardcoded.

| Server | Why we use it |
|---|---|
| **github** | Read issues/PRs, file changes, repo context for grounded edits |
| **playwright** | Drive the storefront/dashboard in a real browser → screenshot, verify UI |
| **filesystem** | Scoped read/write within the workspace |
| **fetch** | Pull live docs (e.g. Razorpay/Mappls/Next.js) while implementing |

> For the **cloud coding agent**, configure the equivalent MCP JSON in
> **repo Settings → Copilot → Coding agent → MCP**. GitHub + Playwright are available by default;
> add others (and any required deps) via `copilot-setup-steps.yml`.

## Project-level tools & services (the app's own integrations)
These are *Saathi's* dependencies — each follows the **provider ladder** (real provider when keys exist,
keyless fallback otherwise) so the demo always runs:

| Capability | Real provider | Keyless fallback |
|---|---|---|
| Speech-to-text / TTS | **Sarvam AI** (`en/hi/te-IN`) | Browser SpeechSynthesis; on-device only |
| Payments (links/cards) | **Razorpay** (per-merchant keys) + webhook | UPI deep-link/QR + `wa.me`; mock link |
| Address autocomplete | **Mappls (MapmyIndia)** OAuth | **OpenStreetMap (Photon)** — no key |
| Command parsing | LLM (GitHub Models / OpenAI) | Per-language **heuristic** parser |
| Maps/QR | Google Maps embed / QR endpoint (keyless) | — |

## Verification tooling
- `npx tsc --noEmit` — the gate.
- `curl` against `app/api/**` route handlers — exercise server logic directly.
- **Playwright MCP** (or the IDE preview) — drive the UI, resize to mobile, screenshot.

## Adding a new MCP server
1. Add it to `.vscode/mcp.json` under `servers` (use an `inputs` prompt for any secret).
2. If it needs system deps for the cloud agent, install them in `copilot-setup-steps.yml`.
3. Note it here and in the session log when first used.
