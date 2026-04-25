# Brux — Waffle Delivery Platform

Full-stack online ordering and operations platform for a Brussels-style waffle café in Colombo, Sri Lanka.

---

## Overview

Brux is a specialty waffle café that needed a complete, purpose-built delivery platform. No off-the-shelf solution covered the combination of a custom waffle builder, Sri Lankan payment processing (PayHere), and a dedicated kitchen display system for staff. The platform replaces manual order-taking via phone and WhatsApp and handles everything from customer browsing to kitchen fulfilment to admin analytics.

**Who uses it:**
- **Customers** — order online, build custom waffles, track orders
- **Kitchen staff** — manage the live order queue from a wall-mounted display
- **Admin** — manage the menu, delivery settings, and review business analytics

---

## Features

**Customer storefront**
- Browse the menu and add items to cart
- Build a custom waffle — choose base, up to 3 toppings, and sauce — with real-time price calculation
- Pin-drop delivery address on Google Maps; delivery fee calculated dynamically from configurable distance brackets
- Delivery or pickup order type
- Operating hours gate (checkout blocked when the store is closed — enforced server-side)
- PayHere checkout integration
- Customer accounts with order history and saved addresses
- Order confirmation page and itemised email receipt

**Admin dashboard**
- Today's KPIs: order count, revenue, average order value, per-status breakdown
- 30-day revenue trend (bar chart) with 7-day rolling average overlay
- Peak hours breakdown across a 24-hour window
- Top 5 products by quantity sold; top 10 delivery areas by order count
- Full menu CRUD — name, category, description, price, availability toggle
- Product image upload with browser-side 16:9 crop tool before upload
- Product option groups (size variants, add-ons, temperature) with per-option price adjustments
- Order management with search and status filter
- Settings panel: operating hours, delivery zone pricing brackets, custom waffle ingredient prices, delivery radius

**Kitchen display system**
- Real-time order queue with 10-second polling
- Status progression: Order Received → Preparing → Ready → Out for Delivery → Delivered
- Double-tap confirmation on status buttons (prevents mis-taps in a busy kitchen)
- Urgent order flag (red highlight) for cards older than 15 minutes
- Audio alert on new incoming orders via Web Audio API
- WhatsApp shortcut per order with pre-filled status message for the customer
- Filter tabs by status; today-only toggle; fullscreen mode for kitchen monitors
- Batch "clear old orders" action to close out the previous day's queue

---

## Screenshots

**Homepage**
![Homepage](screenshots/homepage.png)

**Menu**
![Menu](screenshots/menu-page.png)

**Waffle Builder**
![Waffle Builder](screenshots/waffle-builder.png)

**Cart**
![Cart](screenshots/cart.png)

**Checkout**
![Checkout](screenshots/checkout.png)

**Delivery Location**
![Delivery Location](screenshots/checkout-delivery-map.png)

**Payment Gateway**
![Payment Gateway](screenshots/payment-gateway.png)

**Order Confirmation**
![Order Confirmation](screenshots/order-confirmation.png)

**Order Tracking**
![Order Tracking](screenshots/order-tracking.png)

**Kitchen Display**
![Kitchen Display](screenshots/kitchen-display.png)

**Admin Dashboard**
![Admin Dashboard](screenshots/admin-dashboard.png)

**Admin — Orders**
![Admin Orders](screenshots/admin-orders.png)

**Admin — Delivery Settings**
![Admin Delivery Settings](screenshots/admin-settings.png)

---

## Tech Stack

### Frontend
- Next.js 14 (App Router), React 18, TypeScript
- Tailwind CSS
- Recharts — admin analytics charts
- `@googlemaps/js-api-loader` — delivery map and distance calculation
- `@medusajs/js-sdk` — storefront API client

### Backend
- Medusa v2 — Node.js e-commerce framework (product catalog, cart/order lifecycle, customer auth)
- PostgreSQL (production), SQLite (local dev)
- Resend — transactional email

### Infrastructure
- **Frontend**: Vercel
- **Backend**: Railway (Docker, Node 20 Alpine, health-checked container)
- **Database**: PostgreSQL (Railway-hosted)
- **File storage**: Supabase Storage (S3-compatible, product images)

### Integrations
- **PayHere** — Sri Lanka's primary payment gateway (redirect-based checkout, MD5 signature webhook verification)
- **Google Maps API** — pin drop for delivery address, Haversine distance calculation, zone validation
- **Resend** — order confirmation emails with itemised HTML template

---

## Architecture

The frontend is a single Next.js deployment with four distinct interfaces sharing the same codebase: the customer storefront, an admin dashboard, a kitchen display, and customer account pages. Next.js middleware enforces route protection — admin and kitchen paths require a valid session cookie before the request reaches any page or API route.

The backend is a Medusa v2 instance. The frontend communicates with it exclusively through Next.js API routes, which keeps backend credentials and the Medusa admin token server-side, and allows server-side validation before any Medusa call.

Cart state has a two-layer design. Regular menu items are standard Medusa line items. Custom waffles — which have no fixed SKU or variant — live in cart metadata as a JSON array. On checkout, the server reconstructs the complete order from that metadata to independently verify the total before generating the PayHere payment signature. This closes the classic client-side price manipulation vector on the payment flow.

Delivery fees are computed using the Haversine formula against configurable distance brackets stored in Medusa store metadata. The admin can adjust delivery zones and pricing from the settings panel without a code deploy.

---

## Security

- **Server-side price validation** — before generating the PayHere hash, the server independently recalculates the order total from the Medusa catalog. Price divergence between client and server aborts the checkout and returns a `price_changed` error.
- **PayHere signature verification** — the MD5 signature (`merchant_id + order_id + amount + currency + MD5(merchant_secret)`) is computed server-side for outbound requests and re-verified on the incoming webhook before any order state is updated.
- **httpOnly session cookies** — admin session token set with `httpOnly: true`, `secure: true`, `sameSite: "strict"`, and a 24-hour expiry. Not accessible to JavaScript.
- **IP-based rate limiting** — custom in-memory rate limiter on the admin login endpoint (10 req/min), hash generation (10 req/min), and PayHere webhook (30 req/min).
- **Content Security Policy** — full CSP header with allowlists for scripts, styles, fonts, images, and connect-src. Paired with HSTS (2-year max-age, `preload`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Permissions-Policy` (camera and microphone disabled; geolocation scoped to self).
- **Operating hours gate** — enforced server-side inside the hash generation endpoint. The client cannot bypass the closed-store check by manipulating the UI.
- **Input validation** — Sri Lankan phone number format enforced at checkout; cart items validated against the live Medusa catalog on checkout page load (stale/unpublished items removed automatically); custom waffle ingredients validated server-side against the admin-configured ingredient list.

---

## My Role

Freelance project — I designed and built the entire platform from scratch, including the Medusa backend configuration, Next.js frontend, payment integration, and deployment pipeline. This covered the customer storefront, admin dashboard, kitchen display system, all API routes, and the DevOps setup across Vercel, Railway, and Supabase.

---

## Status

Final testing and staging. Launch pending client sign-off.

---

> Source code is private due to client confidentiality. Screenshots and architecture details shared with client permission.
