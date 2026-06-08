# 06 · Backlog (Copilot-ready)

Prioritised, scoped work items. Each is sized for a single Copilot Agent session and written so it can
be dropped straight into `/add-feature` or filed as an issue for the cloud coding agent.

Legend: **P0** must-have · **P1** strong · **P2** nice-to-have.

## P0 — close the gaps that judges/users notice
- [ ] **Automated WhatsApp notifications** (owner + customer). Provider ladder: WhatsApp Business via
      Gupshup/Twilio/Meta when keys exist, else the current `wa.me` tap. New-order → owner; status
      change → customer. *Files:* `lib/messages.ts`, new `lib/notify.ts`, `app/api/checkout`, `app/api/order`.
- [ ] **OTP phone verification** at customer signup (so a phone can't be spoofed). Reuse the SMS/WhatsApp
      provider. *Files:* `app/api/customer`, `checkout.tsx`.
- [ ] **Order item-splitting fix**: "2 sugar 1 rice" (no "and"/comma) must yield two items.
      *Files:* `lib/command.ts` (`parseOrderItems`). Add regression matrix to the session log.

## P1 — depth & robustness
- [ ] **Real database** behind the `store.ts` interface (Postgres/Supabase) — keep the function
      signatures, swap the storage. *Files:* `lib/store.ts`, `lib/persist.ts`.
- [ ] **LLM command parsing** path on by default when a key is present; heuristic remains the fallback.
      *Files:* `lib/command.ts`, `lib/extract.ts`.
- [ ] **Mappls eLoc detail** call on address select for clean structured city/pincode.
      *Files:* `lib/address.ts`, `app/api/address`.
- [ ] **Product categories & variants** (1kg/5kg, brands) + storefront search. *Files:* `lib/store.ts`,
      `view.tsx`, `_components/inventory.tsx`.
- [ ] **Offers / coupons** + min-order value. *Files:* `lib/store.ts`, `checkout.tsx`, `api/checkout`.
- [ ] **Encrypt secrets at rest** (Razorpay keys) + harden auth.

## P2 — growth & polish
- [ ] **Offline PWA** (service worker caching the shell).
- [ ] **Custom domain / subdomain** routing (host → shop) + Cloudflare-for-SaaS notes.
- [ ] **Marketing broadcast** (festival offers) over the messaging layer.
- [ ] **Analytics**: best-sellers, repeat-customer rate, revenue trends.
- [ ] **Staff roles / multiple shops** per owner.
- [ ] **GST invoice** generation.
- [ ] **Customer voice ordering** (use the voice stack on the buyer side).

## How to pick one up
1. Open **Saathi Builder** chat mode → `/add-feature` with the item text.
2. Follow Plan→model→API→UI→i18n→verify→log.
3. Move the checkbox here to done and link the session log.

## Known issues (carry-overs)
- Order item-splitting (above).
- Heuristic parser fragile on long/messy speech without an LLM key.
- `.next/types/* 2.ts` duplicate-identifier errors appear when the repo is in an iCloud-synced folder —
  delete the " 2"/" 3" copies before `tsc`, or move the repo out of `~/Documents`.
