# Security

This document describes every security control implemented in the Brux frontend. All details are derived from the actual code; file paths are included for each claim.

---

## Session Cookies

**File:** `app/api/admin/auth/route.ts`

Admin sessions are stored in an httpOnly cookie named `brux_admin_session`. The cookie attributes:

```
Name:     brux_admin_session
Value:    Medusa admin JWT
HttpOnly: true
Secure:   true (when NODE_ENV === "production")
SameSite: Strict
MaxAge:   86400 (24 hours)
Path:     /
```

The `HttpOnly` flag prevents JavaScript from reading the session token, protecting against XSS-based session theft. `SameSite: Strict` prevents the cookie from being sent on cross-site requests, blocking CSRF. The cookie is cleared on logout via `DELETE /api/admin/auth`, which sets `MaxAge: 0`.

Customer JWTs are stored in `localStorage` (key: `brux_customer_token`) rather than cookies, and are sent as a `Bearer` header in API requests that require customer authentication.

---

## Rate Limiting

**File:** `lib/utils/rateLimit.ts`

All public-facing and sensitive API endpoints are rate-limited using an in-memory sliding window keyed by `{ip}:{route}`. The store uses a 60-second window and a 2-minute cleanup interval to prevent unbounded memory growth.

| Endpoint | Limit |
|----------|-------|
| `POST /api/admin/auth` | 10 req/min |
| `POST /api/admin/upload` | 20 req/min |
| `POST /api/auth/register` | 10 req/min |
| `POST /api/auth/forgot-password` | 5 req/min |
| `POST /api/payhere/generate-hash` | 10 req/min |
| `POST /api/payhere` (IPN webhook) | 30 req/min |
| `GET /api/shop/order-history` | 20 req/min |
| `GET /api/shop/order-status` | 30 req/min |

Rate-limited responses return HTTP 429. The implementation is process-local (not shared across multiple instances), which is appropriate for a single-instance deployment.

---

## Server-Side Price Validation

**File:** `app/api/payhere/generate-hash/route.ts`

Price validation is the primary defence against client-side amount tampering. It runs at hash generation time — before the user is redirected to PayHere — and again at webhook receipt.

**At hash generation:**

The server independently calculates the total by pricing every item in `cart.metadata.items` against authoritative sources:

- **Regular items:** unit price is read from the Medusa line item (`cart.items[].unit_price`), not from the client.
- **Items with option groups:** base price from the Medusa line item, plus `priceAdjustment` values from `product.metadata.optionGroups` fetched fresh from Medusa.
- **Custom waffles:** each ingredient (base, toppings, sauce) is priced against the current `store.metadata.waffle_ingredients` config, fetched from Medusa at request time.
- **Delivery fee:** calculated from the `distanceKm` in cart metadata against the `delivery_zones` brackets in store metadata.

The server-calculated total is compared to the client-submitted `amount`. If the difference exceeds 1 LKR, the request returns 400 and no hash is issued. Without a valid hash, PayHere rejects the checkout on its end.

**At webhook receipt:**

`payhere_amount` from PayHere's IPN is compared to the `payhere_amount` stored in cart metadata (written at checkout page time). A mismatch of more than 5% causes the webhook to return 400 and abort order creation. A mismatch under 5% creates the order but writes `amount_mismatch: "true"` to order metadata for admin review.

---

## PayHere Signature Verification

**File:** `app/api/payhere/route.ts`

**Outbound hash** (sent to PayHere at checkout):

```
MD5(merchant_id + order_id + amount + currency + MD5(merchant_secret).toUpperCase()).toUpperCase()
```

This hash is generated server-side only. `PAYHERE_SECRET` is never sent to the client.

**Inbound signature** (received from PayHere at IPN):

```
local_md5sig = MD5(
  merchant_id +
  order_id +
  payhere_amount +
  payhere_currency +
  status_code +
  MD5(merchant_secret).toUpperCase()
).toUpperCase()
```

The computed value is compared to the `md5sig` field PayHere sends. If they don't match, the webhook returns 400 immediately and no order processing occurs. This prevents spoofed IPN callbacks from triggering order creation.

A `WEBHOOK_TEST_SECRET` header bypass is available for local development only; it is guarded by checking for the presence of the environment variable and should not be set in production.

---

## Content Security Policy

**File:** `next.config.mjs`

A `Content-Security-Policy` header is applied to all responses via `next.config.mjs` headers configuration.

```
default-src 'self'

script-src  'self' 'unsafe-inline' 'unsafe-eval' blob:
            https://maps.googleapis.com
            https://maps.gstatic.com
            https://www.payhere.lk
            https://sandbox.payhere.lk

style-src   'self' 'unsafe-inline'
            https://fonts.googleapis.com

font-src    'self'
            https://fonts.gstatic.com

img-src     'self' data: blob:
            https://*.googleapis.com
            https://*.gstatic.com
            https://*.supabase.co

connect-src 'self'
            https://*.googleapis.com
            https://*.supabase.co
            https://{MEDUSA_BACKEND_HOST}
            http://localhost:9000 (dev only)

frame-src   https://www.payhere.lk
            https://sandbox.payhere.lk
            https://www.google.com

worker-src  'self' blob:
```

`'unsafe-inline'` and `'unsafe-eval'` are present to accommodate Google Maps and Next.js's runtime script injection. These are the minimal allowances required for the dependency set.

---

## Transport Security Headers

**File:** `next.config.mjs`

| Header | Value |
|--------|-------|
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(self)` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

HSTS is set to 2 years with `preload`, which is eligible for inclusion in browser preload lists. `X-Frame-Options: DENY` prevents the site from being embedded in any iframe. `Permissions-Policy` blocks camera and microphone access entirely and restricts geolocation to first-party origin only (required for the delivery address picker).

---

## Operating Hours Gate (Server-Side)

**File:** `app/api/payhere/generate-hash/route.ts`, `app/api/operating-hours/route.ts`

The operating hours check runs in `POST /api/payhere/generate-hash` before issuing a hash. It calls the operating hours logic directly (not the public API endpoint) and returns 403 if `canOrder` is false.

Because the hash is required to initiate a PayHere payment, a customer cannot place an order outside operating hours even if they manipulate the client-side UI state. The gate evaluates:

1. Current hour in `Asia/Colombo` timezone (via `Intl.DateTimeFormat` with `hourCycle: 'h23'`).
2. `opening_hour` and `closing_hour` from store metadata (closing hour 24 = end of current calendar day, not midnight of the next).
3. `store_open` metadata flag — if false, blocks regardless of time.
4. `accepting_orders` metadata flag — if false, blocks regardless of time.

The `GET /api/operating-hours` route is marked `export const dynamic = "force-dynamic"` to prevent Next.js from serving a cached response, ensuring the gate always reflects the current time and metadata state.

---

## Input Validation

**File:** `lib/utils/validators.ts`, various API routes

| Input | Validation |
|-------|-----------|
| Phone number | Must match `/^\+?[0-9]{7,15}$/` at registration; Sri Lanka format (`/^(\+94\|0)[0-9]{9}$/`) in some checkout paths |
| Email | Standard format check |
| Password | Minimum 8 characters |
| File upload MIME type | Allowed types: `image/jpeg`, `image/png`, `image/webp`, `image/gif` — checked against both the declared Content-Type and the file extension to detect spoofing |
| File upload size | Maximum 5 MB; enforced before forwarding to Medusa |
| Waffle ingredients | Every submitted `base`, `topping`, and `sauce` is validated against the live ingredient list from store metadata — unknown ingredient names are rejected |
| Delivery location | Coordinates are checked against the Haversine distance from the store; out-of-range coordinates return 400 |
| Cart total | Items array is validated by re-fetching each product from Medusa; stale prices from the client are not trusted |
| Delivery zone parameters | `fromKm`, `toKm`, `price` are validated for type and range before being stored |
| Delivery radius | Must be positive and no greater than 100 km |

**File:** `lib/utils/sanitizeError.ts`

Error messages returned to clients are sanitized: file paths and stack traces are stripped, and messages are truncated to 200 characters. Errors are mapped to generic messages before leaving the server process.

---

## Middleware Route Protection

**File:** `middleware.ts`

The middleware runs before every request that is not a static asset or Next.js internal route.

**Protected page routes** — redirect to `/admin/login` if `brux_admin_session` cookie is absent or empty:

```
/admin           (all sub-paths, excluding /admin/login)
/kitchen         (all sub-paths)
```

**Protected API routes** — return 401 JSON if `brux_admin_session` cookie is absent or empty:

```
/api/admin/*     (all sub-paths, with exceptions below)
```

**Public exceptions within `/api/admin/*`** — allowed through without authentication:

```
GET  /api/admin/delivery-zones      (required by checkout flow)
GET  /api/admin/waffle-ingredients  (required by checkout flow)
GET  /api/admin/delivery-radius     (required by checkout flow)
POST /api/admin/auth                (login endpoint itself)
```

All other routes (`/(site)/`, `/shop/`, `/auth/`, `/api/auth/*`, `/api/shop/*`, `/api/payhere/*`, `/api/operating-hours`) are public and not checked by the middleware. Customer-facing API routes that require authentication (e.g., `/api/shop/order-history`) handle their own token validation inline.

The middleware does not attempt to validate or decode the JWT inside `brux_admin_session` — it checks presence only. Token validity is enforced by Medusa when the token is used in downstream API calls; a 401 from Medusa triggers automatic token refresh in `lib/medusa/adminToken.ts`.
