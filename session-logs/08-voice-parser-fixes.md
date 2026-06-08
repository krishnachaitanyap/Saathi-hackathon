# Session 08 · Voice-parser accuracy fixes

> _Backfilled from the build history._

- **Date:** 2026-06-07
- **Goal:** Fix two real misparses: (a) Telugu "add product" dumping the whole sentence as the name;
  (b) "add vitamin E capsules" (no price) returning "didn't understand".

## Copilot setup
- **Surface / mode:** Agent
- **Chat mode:** Saathi Builder
- **Tools / MCP:** codebase, editFiles, runCommands (curl `/api/command`)
- **Prompts:** `/fix-voice-command` (twice)

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/command.ts` | `cleanTokens` (strip `₹`/digits/punctuation before stop-word filter); `nameBeforePrice` (name = text before the price); price **optional** for `add_product`; expanded en/hi/te stop lists with transliterated command words (item/add/do, inventory/catalog, flavour, rupees) | Correct name/price extraction for code-mixed speech |
| `lib/messages.ts` | `productAdded` reads gracefully when price is 0 ("Tell me the price when ready") | No "₹0" |

## Verification (regression matrix via `curl /api/command`)
- TE "కొత్త ఇటమ్ యాడ్ చెయ్. బర్బన్ బిస్కెట్ ₹50… చాక్లెట్ ఫ్లేవర్" → `add_product name="బర్బన్ బిస్కెట్" price=50` ✅
- EN/HI add with price ✅ · update_price (en/hi/te) ✅
- **No price:** EN/HI/TE "add vitamin E capsules" → `add_product price=0` ✅
- **Must NOT misclassify:** "add 200 to Ravi khata" → `khata_add` ✅ · "new order for Ravi…" → `order_add` ✅
- `npx tsc --noEmit` → clean

## Decisions & trade-offs
- Punctuation-aware tokenization was the root fix — stop words like `రూపాయలు.` were leaking due to the
  trailing period; the leftover `₹` was also leaking.
- Kept amount-bearing intents (khata/order/payment) **before** the broad add/new fallback to avoid
  misclassification.
- Still heuristic — an **LLM key** is the real robustness upgrade (backlog P1).

## Copilot reflection
- **Worked well:** the regression-matrix discipline (re-running all 3 languages) caught the
  pre-existing order item-splitting bug ("2 sugar 1 rice" merges) — filed to backlog.
- **Needed steering:** had to be explicit that price should be optional, not required.

## Follow-ups
- [ ] Order item-splitting fix → backlog P0
- [ ] LLM parsing path → backlog P1
