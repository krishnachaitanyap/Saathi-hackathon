---
mode: agent
description: Add a feature to Saathi end-to-end (data → API → UI → i18n → verify)
tools: ['codebase', 'editFiles', 'runCommands', 'search']
---

# Add a Saathi feature

You are implementing a feature in the Saathi codebase (`maata_src/maata`). Follow the house rules in
`.github/copilot-instructions.md` and the path instructions.

Feature request: **${input:feature:Describe the feature}**

Work in this order and show the diff at each step:

1. **Plan** — restate the feature, list the files you'll touch (`lib/store.ts` model? `app/api/**` route?
   UI component? `lib/i18n.ts` strings?), and call out the trade-offs.
2. **Data/model** — extend `lib/store.ts` (types + functions). Keep state on `globalThis`; call `save()`
   after mutations.
3. **API** — add/extend an `app/api/**/route.ts` handler. Validate **server-side** (money, stock,
   serviceability, PIN). Use correct status codes.
4. **UI** — wire the client/server components. Reuse existing patterns and CSS.
5. **i18n** — add every new user-facing string to `en`, `hi` **and** `te` in `lib/i18n.ts`.
6. **Verify** — run `npx tsc --noEmit` (from `maata_src/maata`); `curl` the new endpoint and/or describe
   how you drove the UI. Don't claim success without evidence.
7. **Log** — append a session entry using `Saathi-hackathon/session-logs/_TEMPLATE.md`.

Keep the diff small. Prefer keyless/graceful-degradation. End with a short, honest summary of what's
verified vs. assumed and any demo-grade shortcuts taken.
