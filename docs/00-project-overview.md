# 00 · Project overview

## The problem
India has ~13 million kirana (neighbourhood) shops. Most owners can't type fluently in English, can't
build a website, and live on WhatsApp + UPI + a paper credit ledger (khata). Existing e-commerce tools
assume literacy, typing, dashboards and onboarding flows they'll never complete.

## The idea
**Saathi lets a shopkeeper create a live online store by *speaking* for ~60 seconds** in Hindi, Telugu
or English. No typing, no tech. From that one utterance we extract the shop name, area, items, prices,
WhatsApp number and UPI ID, and generate a storefront customers can order from.

## What it does today
- **Voice onboarding** → live storefront at `/s/<slug>` (Sarvam STT, hands-free VAD auto-stop).
- **Trilingual** everywhere — en / hi / te, switchable.
- **Storefront commerce**: cart → checkout with **structured delivery address** (Mappls/OSM
  autocomplete + saved addresses), **serviceability** check (GPS radius OR serviceable cities),
  delivery fee + free-delivery threshold + time slots, and payment via **WhatsApp / UPI / Cash-on-
  Delivery / card (Razorpay)**.
- **Customer signup at checkout** (phone-based) with preferred language + saved address book.
- **Owner dashboard** (click *and* voice): KPIs, sales chart, customers, orders with payment status &
  COD, new-order alert (poll + chime), inventory with stock + low/out, per-merchant integrations,
  delivery-zone config, shareable catalog.
- **Order loop**: new → preparing → ready → out-for-delivery → delivered; stock decrements on order;
  out-of-stock guard; message-customer-on-WhatsApp.
- **Khata** (credit ledger), **ad-hoc payment links**, **Razorpay webhook** for auto paid-status.
- **Voice command console + voice assistant** that answers and renders the data on screen.
- **PWA**: installable, themed, mobile-first, responsive, generated icons.
- **Persistence**: file-based store so links/orders survive restarts.

## Why it can win a hackathon
- **Real, underserved user** and an unusually natural interface (voice, vernacular, non-literate-friendly).
- **Complete commerce loop**, India-native (UPI/COD/WhatsApp/khata/pincode), not a toy.
- **Honest production story**: clear provider ladders and a documented path from demo-grade to production.

## The "built with Copilot" angle
This folder documents how the tool is developed with GitHub Copilot — custom instructions, prompt
files, a chat mode, the coding-agent environment, MCP tools, and a per-session journal. The goal is a
**reproducible, auditable AI-assisted build**, not a black box.

## App location & quick links
- Code: `../maata_src/maata/` · Run: `npm run dev` → http://localhost:3000
- Demo: `/s/demo-shop` · dashboard PIN `1234` · login `9999999999` / `demo1234`
