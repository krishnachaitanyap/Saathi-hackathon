# Session 04 · Cart, checkout & customer signup

> _Backfilled from the build history._

- **Date:** 2026-06-07
- **Goal:** Let customers combine items into one order and check out; sign customers up at checkout
  (no separate onboarding).

## Copilot setup
- **Surface / mode:** Agent
- **Tools / MCP:** codebase, editFiles, runCommands, browser/preview
- **Prompts:** `/add-feature "cart + checkout"`, `/add-feature "customer signup at checkout"`

## What we built / changed
| File | Change | Why |
|---|---|---|
| `app/s/[slug]/view.tsx` | add-to-cart steppers, floating cart bar | Multi-item shopping |
| `app/s/[slug]/checkout.tsx` | checkout sheet: itemized total, name/phone, pay via WA/UPI/card | One order, one payment |
| `app/api/checkout` | record cart as an order; mint Razorpay link for `card` | Server-side order creation |
| `lib/store.ts` | `CustomerProfile` (phone key, preferred lang), `upsertCustomer`, `noteCustomerOrder` | First-class customers |
| `app/api/customer` | phone lookup (recognise returning shopper) | "Welcome back" + prefill |
| `lib/i18n.ts` | cart/checkout/signup strings (en/hi/te) | Trilingual |

## Verification
- `npx tsc --noEmit` → clean
- `curl /api/checkout` → order appears in dashboard (`#A5 … status=new`, itemized).
- New phone → `customerIsNew:true`; repeat → `false`; "Welcome back, Radha" shown in UI.

## Decisions & trade-offs
- Replaced per-item quick-buy with a **cart** (groceries are multi-item).
- **Frictionless signup, not authenticated login** — flagged OTP as a follow-up.
- Preferred language captured from the storefront language the customer is using.

## Copilot reflection
- **Worked well:** end-to-end wiring (UI → API → store) in one pass.
- **Needed steering:** keeping the order *recorded* even when the WhatsApp hand-off tab is blocked.

## Follow-ups
- [x] Delivery address + serviceability → Session 05
- [ ] OTP verification → backlog P0
