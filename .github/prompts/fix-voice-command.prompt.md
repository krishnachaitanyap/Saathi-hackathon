---
mode: agent
description: Diagnose & fix a misparsed voice command in Saathi (all 3 languages)
tools: ['codebase', 'editFiles', 'runCommands', 'search']
---

# Fix a voice-command parse

A voice command is being misunderstood. Fix the heuristic parser in `maata_src/maata/lib/command.ts`
per `.github/instructions/voice-commands.instructions.md`.

Transcript that failed: **${input:transcript:Paste the exact transcript}**
Language: **${input:lang:en|hi|te}**
Expected result: **${input:expected:e.g. add_product name="..." price=...}**

Steps:
1. **Reproduce** — `POST /api/command` with the transcript and show the wrong `cmd` JSON.
2. **Diagnose** — is it the trigger regex, the `stop` list (punctuation/transliteration leaking in),
   `nameBeforePrice`, command ordering, or a missing optional-price case?
3. **Fix** — make the minimal change. If it's a word-leak, extend the `stop` list for that language
   (native **and** transliterated). Keep `cleanTokens` punctuation-aware.
4. **Regression test** — re-run the command for **all three languages** plus: add-with-price,
   add-without-price, update-price, khata-add (must stay khata), new-order (must stay order).
5. **Verify** — `npx tsc --noEmit` clean.
6. **Log** — record the before/after `cmd` JSON and the regression results in a session log.

Print the final `cmd` JSON for the fixed transcript and the regression matrix.
