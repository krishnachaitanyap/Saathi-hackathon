# 05 · Architecture

Context for Copilot so edits land in the right place. The app lives in `maata_src/maata/`.

## Stack
- **Next.js 15 (App Router) + TypeScript**, React server & client components.
- **State**: in-memory registry on `globalThis` (survives dev hot-reload) + **file persistence** to
  `.data/saathi.json` (loaded on boot via `instrumentation.ts`, autosaved every ~2.5s, plus explicit
  `save()` on key writes).
- **Voice**: Sarvam AI STT/TTS; browser SpeechSynthesis fallback; VAD (Web Audio AnalyserNode) for
  hands-free auto-stop.
- **Parsing**: heuristic per-language command parser (`lib/command.ts`); optional LLM path.
- **Payments**: Razorpay payment links (per-merchant) + webhook; keyless UPI deep-link/QR; `wa.me`.
- **Address**: Mappls autocomplete → OpenStreetMap (Photon) fallback.
- **PWA**: `app/manifest.ts`, generated icons (`app/icon.svg`, `app/apple-icon.tsx`,
  `app/icons/maskable/route.tsx`), `viewport`/`theme-color` in `app/layout.tsx`.

## Directory map
```
maata_src/maata/
├── instrumentation.ts          # boot hook: load persisted store + start autosave
├── app/
│   ├── layout.tsx              # metadata, viewport/theme-color, fonts, top bar
│   ├── manifest.ts             # PWA manifest
│   ├── icon.svg / apple-icon.tsx / icons/maskable/route.tsx
│   ├── page.tsx                # landing (animated)
│   ├── s/[slug]/
│   │   ├── page.tsx + view.tsx # storefront (cart, delivery hint)
│   │   ├── checkout.tsx        # cart → checkout sheet (address, serviceability, payments)
│   │   ├── dashboard/page.tsx  # owner dashboard (click + voice)
│   │   ├── assistant/page.tsx  # voice assistant (answers + on-screen panels)
│   │   └── manage/page.tsx     # voice command console (PIN-gated)
│   ├── _components/            # nav, langbar, useVoice, speak, waveform, share,
│   │                           #   integrations, inventory, servicearea, brandicons
│   └── api/                    # route handlers (see below)
└── lib/
    ├── store.ts                # ShopProfile, Product, Order, CustomerProfile, DeliveryAddress;
    │                           #   CRUD + orders + khata + stock + serviceability + delivery + customers
    ├── command.ts              # voice-command parser (CFG[lang], cleanTokens, nameBeforePrice)
    ├── i18n.ts                 # Lang + UIStrings/WizardStrings/DashStrings/AsstStrings (en/hi/te)
    ├── messages.ts             # localized command replies
    ├── extract.ts              # onboarding: transcript → shop profile
    ├── persist.ts              # load()/save()/startAutosave() (file persistence)
    ├── address.ts              # suggestAddresses(): Mappls → OSM
    ├── auth.ts                 # demo accounts (scrypt) + session cookie
    ├── seed.ts                 # ensureDemo(): the demo-shop fixture
    ├── brand.ts                # BRAND / BRAND_MARK / TAGLINE
    ├── payments/               # razorpay.ts, links.ts (upi/qr/wa)
    └── voice/sarvam.ts         # transcribe()/synthesize()/sarvamConfigured()
```

## Key API routes (`app/api/**`)
- `build` — transcript → `createShop` (+ attach to session, `save()`).
- `command` — run a voice command (PIN-gated); returns localized message + parsed `cmd`.
- `transcribe` / `tts` — Sarvam STT / TTS (204 if not configured).
- `shop` — owner dashboard read (PIN-gated): KPIs, orders, customers, sales, serviceArea, delivery, newOrders.
- `checkout` — **public**: serviceability gate → stock guard → totals (+ delivery fee) → `addOrder` →
  decrement stock → upsert customer; mints Razorpay link for `method=card`.
- `customer` — phone lookup (recognise returning shopper, return saved addresses).
- `address/suggest` — autocomplete proxy (Mappls/OSM, biased to shop location).
- `order` — owner actions: advance status, mark paid/unpaid, mark new orders seen (PIN-gated).
- `webhooks/razorpay` — HMAC-verified → mark order paid by `reference_id`.
- `shop/service`, `shop/integrations`, `shop/pin`, `shop/seed`, `product`, `pay`, `demo`,
  `auth/{signup,login,me}`.

## Cross-cutting rules
- **Server-authoritative** money/stock/serviceability (never trust the client).
- **Provider ladder** for every external dependency (keyless demo).
- **Trilingual** copy in `lib/i18n.ts`.
- **Persist** after writes.

## Demo-grade vs production (be explicit when touching these)
| Area | Demo today | Production upgrade |
|---|---|---|
| Persistence | single JSON file | Postgres / Supabase |
| Auth | in-memory scrypt + cookie | real auth + OTP for customers |
| Secrets | in-memory / `.env` plaintext | KMS / vault, encrypted at rest |
| Images | client-resized data URLs | object storage (S3 / Cloudinary) |
| Owner alerts | dashboard poll + chime | Web Push / WhatsApp Business API |
| Address structure | heuristic parse (OSM) | Mappls eLoc detail for clean fields |
