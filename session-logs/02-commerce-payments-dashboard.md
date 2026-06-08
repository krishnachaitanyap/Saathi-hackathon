# Session 02 · Commerce, payments & the dashboard

> _Backfilled from the build history._

- **Date:** 2026-06-06
- **Goal:** Add the things a shop actually needs — orders, khata, payments, inventory — and a manage
  dashboard usable by **both click and voice**.

## Copilot setup
- **Surface / mode:** Agent
- **Chat mode:** Saathi Builder
- **Tools / MCP:** codebase, editFiles, runCommands
- **Prompts:** `/add-feature` (orders/khata/payments), `/fix-voice-command`

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/store.ts` | orders, khata ledger, pay links, integrations, inventory | Core shop state |
| `lib/command.ts` | per-language command parser (update_location, setup_upi, orders, price, khata, show…) | Manage by voice |
| `lib/messages.ts` | localized command replies | Spoken/printed confirmations |
| `lib/payments/razorpay.ts` | per-merchant payment links (own keys → their bank) | Real settlement |
| `lib/payments/links.ts` | keyless UPI deep-link + QR + `wa.me` | Works with no keys |
| `app/s/[slug]/dashboard/page.tsx` | KPIs, sales chart, customers, orders, inventory, integrations | Owner cockpit |
| `app/s/[slug]/assistant` + `manage` | voice assistant (answers + panels) + voice console | Voice-first ops |
| `app/api/*` | command, shop, order, pay, product, integrations, demo, auth | Server endpoints |

## Verification
- `npx tsc --noEmit` → clean
- `curl` command/order/pay endpoints; advanced order status via dashboard.

## Decisions & trade-offs
- **Per-merchant Razorpay** (not a marketplace) so money goes to the shop's own bank.
- PIN-gated owner endpoints; consistent `401 locked` pattern.
- In-memory store flagged as the #1 production gap (addressed in Session 03).

## Copilot reflection
- **Worked well:** generating the parser CFG + message tables across three languages.
- **Needed steering:** query vs. command disambiguation (e.g. "what is my location" was *setting* it) —
  required guard rules and a `show` panel.

## Follow-ups
- [x] Persistence + brand/UX polish → Session 03
