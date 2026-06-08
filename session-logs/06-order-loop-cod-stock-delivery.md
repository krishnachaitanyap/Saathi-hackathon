# Session 06 · Order loop, COD, stock guard & delivery logistics

> _Backfilled from the build history._

- **Date:** 2026-06-07
- **Goal:** Close the commerce loop — owner alerts + customer status, payment status + Cash-on-Delivery,
  stock decrement + out-of-stock guard, and delivery fee/threshold/slots. (User picked "all four".)

## Copilot setup
- **Surface / mode:** Agent
- **Tools / MCP:** codebase, editFiles, runCommands, browser/preview
- **Prompts:** `/add-feature` for each of the four, built as one sequenced change

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/store.ts` | Order: `paymentMethod/paymentStatus/amount/deliveryFee/slot/delivery/seenByOwner`; `out_for_delivery` status; `checkStock`/`decrementStock`/`setOrderPayment`/`deliveryFeeFor`/`newOrderCount`/`markOrdersSeen`/`findShopOrderByCode` | Payment + stock + delivery + alert model |
| `app/api/checkout` | stock guard (`409`), subtotal + delivery fee, COD, decrement on order | Server-authoritative money/stock |
| `app/api/order` | advance status, mark paid/unpaid, mark new orders seen | Owner actions |
| `app/api/webhooks/razorpay` | HMAC-verified → mark paid by `reference_id` | Payment reconciliation |
| `app/s/[slug]/checkout.tsx` | COD button, subtotal/delivery/total, slot chips | Buyer side |
| `app/s/[slug]/dashboard/page.tsx` | new-order alert (poll + chime), payment pills + mark-paid, message-customer, address/slot on rows | Owner side |
| `app/_components/servicearea.tsx` | delivery fee / free-above / slots | Delivery config |

## Verification
- `npx tsc --noEmit` → clean
- `curl` matrix: COD order (₹44+₹20) ✅ · subtotal ≥ ₹300 → free delivery ✅ · Tea stock 2, order 5 →
  `409 out_of_stock` ✅ (stock decremented across orders) · `newOrders` count + delivery settings ✅.
- UI: COD button + price breakdown + slots; dashboard alert, COD/Unpaid pills, mark-paid toggle (→ paid),
  alert clears on click. Sugar inventory visibly dropped 4→3 after an order.

## Decisions & trade-offs
- Owner alert is **dashboard poll + chime** (not a phone push) — true push = Web Push / WhatsApp API (backlog).
- Customer status update is **owner-tap WhatsApp** today; automated messaging is P0 backlog.
- Razorpay webhook built but **dormant until keys + webhook secret** configured; manual mark-paid covers demo.

## Copilot reflection
- **Worked well:** sequencing four interdependent features through one Order-model change.
- **Needed steering:** keeping `OrderStatus` exhaustive (added `out_for_delivery` everywhere `tsc` flagged).

## Follow-ups
- [x] Mobile + PWA → Session 07
- [ ] Automated WhatsApp notifications, OTP → backlog P0
