---
description: Heuristic voice-command parser rules for Saathi
applyTo: "maata_src/maata/lib/command.ts,maata_src/maata/lib/extract.ts"
---

# Voice-command parser rules

`lib/command.ts` turns a transcript (in `en`/`hi`/`te`) into a typed `ShopCommand`. It is **heuristic
and per-language** (`CFG[lang]`), with an optional LLM path when a model key is set. Speech is often
**code-mixed / transliterated** (e.g. Telugu "ఇటమ్ యాడ్ చెయ్" = "item add do") — design for that.

## When adding or fixing a command
1. Add **native + transliterated** trigger words for **all three** languages in `CFG[lang]`.
2. Extend the per-language **`stop` word list** with command/filler words so they don't leak into the
   extracted item name (e.g. item/add/do, inventory/catalog, flavour, rupees).
3. Use **`cleanTokens`** — it strips digits, the `₹` symbol and punctuation **before** filtering stop
   words (tokens like `రూపాయలు.` won't match a stop list if punctuation is still attached).
4. For "add item" / "set price", get the name with **`nameBeforePrice(t, cfg)`** — the product name is
   the text *before* the price number; trailing descriptors (a flavour) are dropped.
5. **Price is optional** for `add_product` (default `0`; owner can set it later). Keep the confirmation
   message graceful when price is `0`.
6. Keep command ordering safe: amount-bearing intents (khata/payment/order) are matched **before** the
   broad `add`/`new` fallback so they aren't misclassified as products.

## Always regression-test (and record in the session log)
Run these via `POST /api/command` and confirm the `cmd` JSON, for **each** language:
- add item **with** price · add item **without** price
- update price · out-of-stock / back-in-stock
- khata add (must NOT become a product) · new order (must NOT become a product)

## Known limitations (be honest)
- Heuristic only unless an LLM key is configured — long/messy utterances are fragile.
- Order item-splitting for "2 sugar 1 rice" (no "and"/comma) is weak — see backlog.
