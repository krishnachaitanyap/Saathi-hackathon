# Session 05 · Delivery address & serviceability

> _Backfilled from the build history._

- **Date:** 2026-06-07
- **Goal:** Capture a proper structured delivery address (selectable + creatable, with autocomplete) and
  let a shop define where it delivers (GPS radius + serviceable cities).

## Copilot setup
- **Surface / mode:** Agent
- **Tools / MCP:** codebase, editFiles, runCommands, fetch (Mappls/OSM), browser/preview
- **Prompts:** `/add-feature "structured delivery address + autocomplete"`,
  `/add-feature "serviceability: radius + cities"`

## What we built / changed
| File | Change | Why |
|---|---|---|
| `lib/store.ts` | `DeliveryAddress`, saved address book, `serviceCities/serviceRadiusKm/lat/lng`, `checkServiceable`, `haversineKm`, `setDeliverySettings` | Address + geo-fence model |
| `lib/address.ts` | `suggestAddresses()` — **Mappls** (OAuth) → **OpenStreetMap (Photon)** fallback | Autocomplete, keyless demo |
| `app/api/address/suggest` | proxy biased to shop location | Keep tokens server-side |
| `app/api/shop/service` | owner sets cities/radius/location (PIN) | Define delivery zone |
| `app/s/[slug]/checkout.tsx` | saved-address picker + autocomplete + manual fields + "use my location" + live serviceability banner | Easy address selection |
| `app/_components/servicearea.tsx` | dashboard delivery-area card | Owner config |
| `lib/i18n.ts` | address/serviceability strings (en/hi/te) | Trilingual |

## Verification
- `npx tsc --noEmit` → clean
- Serviceability matrix via `curl`: in-city ✅ · far city → `422 city_not_served` · within-radius GPS ✅ ·
  far GPS (1253 km) → `422 out_of_range`.
- Autocomplete returned real Hyderabad addresses (pincode + coords); selecting one fed the geo-fence.

## Decisions & trade-offs
- User chose **radius + cities** (OR logic): cities are the reliable fallback when GPS is denied.
- **Mappls** chosen for Indian address quality; **OSM** keyless fallback runs today (no key yet).
- OSM city/pincode parsing is heuristic → Mappls eLoc detail is the production upgrade (backlog).

## Copilot reflection
- **Worked well:** the provider-ladder pattern transferred cleanly from payments to address.
- **Needed steering:** debounced autocomplete UX + assigning client-side ids to legacy saved addresses
  (React key warning).

## Follow-ups
- [x] Close the order loop + COD + stock + delivery logistics → Session 06
