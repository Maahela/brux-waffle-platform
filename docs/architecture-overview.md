# Architecture Overview

Brux Waffles is a full-stack food-ordering application built on a single Next.js 14 deployment backed by a self-hosted Medusa v2 instance. The frontend handles storefront, admin, kitchen display, and customer account — four distinct user-facing interfaces — without separate services or a CDN edge layer between them.

---

## Four Interfaces in One Deployment

All four interfaces live under a single Next.js App Router tree and share the same build artifact and runtime process:

| Interface | Path prefix | Auth |
|-----------|-------------|------|
| Customer storefront | `/(site)/`, `/shop/`, `/auth/` | Optional (`brux_customer_token` cookie) |
| Customer account | `/account/` | Required (`brux_customer_token`) |
| Admin dashboard | `/admin/` | Required (`brux_admin_session` cookie) |
| Kitchen display | `/kitchen/` | Required (`brux_admin_session` cookie) |

Route protection is enforced in `middleware.ts` before a request reaches any page or API handler. The admin and kitchen routes share the same session cookie, so any admin-authenticated user can access both. The middleware allows a small set of admin API endpoints through without authentication — specifically `GET /api/admin/delivery-zones`, `GET /api/admin/waffle-ingredients`, and `GET /api/admin/delivery-radius` — because those are consumed by the public checkout flow.

---

## API Proxy Pattern

The frontend contains 19 Next.js API routes under `app/api/`. These are not thin pass-throughs; they perform authentication, validation, price calculation, and business logic before (or instead of) forwarding to Medusa.

The pattern serves three purposes:

1. **Secret isolation.** The Medusa admin credentials and PayHere secret never leave the server. Client code only reaches `NEXT_PUBLIC_*` values.
2. **Request shaping.** Medusa v2's API surface has quirks (inventory fields on variant updates cause 422s; the completeCartWorkflow reliably returns 409 even on success). The API layer absorbs and handles these.
3. **Business rule enforcement.** Price validation, operating hours gating, and delivery radius checks happen server-side in the API routes, not in client code that can be bypassed.

The Medusa admin token is cached at module level in `lib/medusa/adminToken.ts` with a 23-hour TTL and a Promise-based lock to prevent concurrent reauthentication under load.

---

## Dual-Layer Cart Design

Cart state lives in two places simultaneously:

**Medusa cart** — canonical record for line items with quantity and unit price. Each product or variant that maps to a Medusa entity gets a line item here. This is what Medusa uses to complete an order.

**localStorage snapshot** — a JSON array stored under `brux_cart` that mirrors what the user sees in the UI. This layer carries information Medusa cannot: selected option group names and price adjustments (stored as `selectedOptions[]` on each item), the custom waffle details object (`base`, `toppings[]`, `sauce`), and the `customWaffle` boolean flag that tells checkout to skip the Medusa line item lookup.

On mount, `CartContext.tsx` hydrates by reading the Medusa cart ID from `localStorage` (`brux_cart_id`), fetching the live Medusa cart, then cross-referencing each line item against the localStorage snapshot to restore option metadata that Medusa doesn't store.

Custom waffles are not Medusa products. They exist only in the localStorage snapshot. They have no variant ID and no Medusa line item. Their price is calculated client-side from ingredient config, then re-validated server-side at hash generation using the current ingredient prices from store metadata.

To prevent Medusa cart lock contention when multiple items are added quickly, `CartContext.tsx` serializes all line item operations through a module-level Promise chain (`lineItemQueueTail`).

---

## Delivery Fee Calculation

Delivery fees use a Haversine-formula distance calculation against the store's fixed coordinates (6.897812, 79.872738 — Colombo, Sri Lanka), then a lookup against configurable distance brackets stored in Medusa store metadata.

**Distance calculation** (`lib/maps/delivery-radius.ts`):

```
Δlat = lat2 - lat1  (in radians)
Δlng = lng2 - lng1  (in radians)
a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlng/2)
c = 2 × atan2(√a, √(1−a))
distance = 6371 × c  (km)
```

The delivery radius (default 7.5 km) is stored in store metadata and returned by `GET /api/admin/delivery-radius`. Location validation (`POST /api/shop/validate-location`) checks the customer's coordinates against this radius before allowing checkout to proceed.

**Fee brackets** are stored as an array in `store.metadata.delivery_zones`:

```json
[
  { "id": "1", "fromKm": 0,  "toKm": 2,  "price": 100 },
  { "id": "2", "fromKm": 2,  "toKm": 4,  "price": 200 },
  { "id": "3", "fromKm": 4,  "toKm": 7,  "price": 350 },
  { "id": "4", "fromKm": 7,  "toKm": 10, "price": 500 }
]
```

At hash generation time, the server reads the `distanceKm` value from cart metadata and finds the matching bracket. Pickup orders always get a delivery fee of zero, regardless of distance.

---

## PayHere Payment Flow

PayHere is a Sri Lankan payment gateway that uses a server-redirect model: the client submits a form to PayHere's hosted checkout page, and PayHere calls back to the merchant's IPN (webhook) endpoint after payment.

The flow has three server-side touchpoints in this system:

1. **`POST /api/payhere/generate-hash`** — called by the checkout page before redirect. Validates the store is open, re-prices the cart server-side, and returns an MD5 hash that PayHere uses to verify the request wasn't tampered with.

2. **PayHere hosted checkout** — the client submits a hidden form to PayHere's URL. No server involvement at this step.

3. **`POST /api/payhere`** — PayHere's IPN callback after payment. Verifies the inbound signature, creates the Medusa order, persists order metadata, and sends the confirmation email.

Full details are in [`payment-flow.md`](payment-flow.md).

---

## Operating Hours Gate

Operating hours are enforced in the Asia/Colombo timezone. The store has two independent control flags in addition to time-based logic:

- `store_open` — master toggle; if false, all ordering is blocked regardless of time.
- `accepting_orders` — secondary toggle; blocks new orders while the store itself may be visible.

`GET /api/operating-hours` computes the current hour in Colombo, checks both flags, and returns an `isOpen` and `canOrder` boolean. The route is marked `export const dynamic = "force-dynamic"` to prevent Next.js from caching the response.

The gate is enforced at the server side in `POST /api/payhere/generate-hash` — the hash will not be issued if `canOrder` is false, making it impossible to initiate a PayHere payment outside operating hours even if the client-side UI check is bypassed.

---

## Data Persistence Strategy

| Data | Where stored | Key / field |
|------|-------------|-------------|
| Cart items (UI state, options, custom waffles) | `localStorage` | `brux_cart` |
| Medusa cart ID | `localStorage` | `brux_cart_id` |
| Customer JWT | `localStorage` | `brux_customer_token` |
| Customer profile (name, email, phone) | `localStorage` | `brux_user_name`, `brux_user_email`, `brux_user_phone` |
| Saved delivery address | `localStorage` | `brux_saved_address` |
| Admin session | httpOnly cookie | `brux_admin_session` |
| Delivery zones, radius | Medusa store metadata | `delivery_zones`, `delivery_radius_km` |
| Operating hours + overrides | Medusa store metadata | `operating_hours` object |
| Waffle ingredient config + pricing | Medusa store metadata | `waffle_ingredients` |
| Product option groups + pricing | Medusa product metadata | `optionGroups` array |
| Order details (address, items, payment) | Medusa order metadata | see [`data-model.md`](data-model.md) |
| Product images | Supabase Storage (via Medusa upload proxy) | public CDN URL |

Supabase is not accessed directly from the frontend. File uploads go through `POST /api/admin/upload`, which validates the file and forwards it to Medusa's upload endpoint. Medusa writes to Supabase and returns the public URL.
