# Payment Flow

Brux uses [PayHere](https://www.payhere.lk/), a Sri Lankan payment gateway, with its hosted checkout model. The merchant never handles raw card data. Instead, the flow uses server-generated hash signatures to prove request integrity, and a webhook (IPN callback) to confirm payment and trigger order creation.

---

## 1. Checkout Page — Before Redirect

Before the user is sent to PayHere, the checkout page (`/shop/checkout`) does the following client-side:

- Validates the delivery address via `POST /api/shop/validate-location` (Haversine check against delivery radius).
- Builds a `metadata` object containing the full cart state — items JSON, delivery coordinates, order type, customer contact details, and the client-calculated total.
- Writes this metadata to the Medusa cart via the Medusa Store API (`PATCH /store/carts/{cartId}`).
- Generates a unique `order_id` in the format `BRX-{timestamp}-{randomSuffix}`.
- Calls `POST /api/payhere/generate-hash` with the order ID, the Medusa cart ID embedded as `BRX-{id}|{cartId}`, and the client-calculated amount.

---

## 2. `POST /api/payhere/generate-hash` — Server-Side Validation and Hash

This endpoint is the critical security boundary before payment. It:

**Gate 1 — Operating hours check**

Fetches the current store status from Medusa store metadata. If `canOrder` is false (either the store is outside opening hours, `store_open` is false, or `accepting_orders` is false), the request is rejected with 403.

**Gate 2 — Merchant ID check**

Validates that the `merchant_id` in the request body matches `NEXT_PUBLIC_PAYHERE_MERCHANT_ID`. A mismatch returns 400.

**Cart extraction and price recalculation**

The `order_id` is in the format `BRX-xxx|{cartId}`. The server splits on `|` to extract the Medusa cart ID, then fetches the full cart from `GET /store/carts/{cartId}?fields=*,items.*,metadata`.

The server then independently prices every item in `cart.metadata.items` (the JSON array written by the checkout page) using one of three paths:

| Item type | Pricing source |
|-----------|---------------|
| Regular product (no options) | `cart.items[].unit_price` from Medusa line item |
| Product with option groups | Base price from Medusa line item + `priceAdjustment` values from `product.metadata.optionGroups` |
| Custom waffle | Sum of `base.price` + each `topping.price` + `sauce.price` from current `store.metadata.waffle_ingredients` |

Delivery fee is looked up by matching `cart.metadata.distanceKm` against the `delivery_zones` brackets in store metadata. Pickup orders receive a delivery fee of zero.

**Amount comparison**

Server-calculated total (items + delivery) is compared to the `amount` submitted by the client. The tolerance is ±1 LKR. If the amounts differ by more, the request is rejected with 400 and an error message indicating a pricing mismatch.

**Hash generation**

```
hash = MD5(
  merchant_id +
  order_id +
  amount_formatted +        ← formatted to 2 decimal places
  currency +                ← "LKR"
  MD5(merchant_secret).toUpperCase()
).toUpperCase()
```

`merchant_secret` is `PAYHERE_SECRET` (server-side only, never exposed to the client).

The response returns `{ hash, amountFormatted }`.

---

## 3. PayHere Redirect

The checkout page receives the hash and amount, then constructs a hidden HTML form with the following fields and submits it to PayHere's hosted checkout URL:

| Field | Value |
|-------|-------|
| `merchant_id` | PayHere merchant ID |
| `return_url` | Redirect after payment |
| `cancel_url` | Redirect if cancelled |
| `notify_url` | IPN webhook URL (`/api/payhere`) |
| `order_id` | `BRX-{timestamp}-{suffix}|{cartId}` |
| `items` | Human-readable order summary |
| `amount` | Server-validated amount, 2 decimal places |
| `currency` | `LKR` |
| `hash` | MD5 hash from step 2 |
| `first_name`, `last_name`, `email`, `phone`, `address`, `city`, `country` | Customer details |

PayHere validates the hash on its end before showing the card entry form. If the hash doesn't match, PayHere rejects the payment — meaning a client-tampered amount will never reach the bank.

In sandbox mode, the form submits to `https://sandbox.payhere.lk/pay/checkout`. In production, `https://www.payhere.lk/pay/checkout`.

---

## 4. `POST /api/payhere` — IPN Webhook and Order Creation

PayHere posts to this endpoint after each payment event. The endpoint is public and must not trust any field without verification.

### Signature verification

The inbound signature is verified as:

```
local_hash = MD5(
  merchant_id +
  order_id +
  payhere_amount +
  payhere_currency +
  status_code +
  MD5(merchant_secret).toUpperCase()
).toUpperCase()
```

If `local_hash !== md5sig` (the value PayHere sends), the request is rejected with 400. In local development only, a `WEBHOOK_TEST_SECRET` header bypass is accepted to allow testing without a live PayHere tunnel.

### Status code routing

| `status_code` | Meaning | Action |
|---------------|---------|--------|
| `2` | Successful | Process order |
| `0` | Pending | Return 200, no action |
| `-1` | Cancelled | Return 200, no action |
| `-2` | Failed | Return 200, no action |
| `-3` | Chargedback | Return 200, no action |

Only `status_code=2` triggers order creation. All others return 200 immediately (PayHere requires a 200 response to stop retrying).

### Order creation workflow

The webhook extracts the Medusa cart ID from the `order_id` field (splitting on `|`), then runs the following sequence:

1. **Early exit check** — searches Medusa admin orders for an existing order matching this `order_id` in metadata. If found, the webhook has already been processed (idempotency) — returns 200 immediately.

2. **Admin authentication** — acquires a Medusa admin token via `lib/medusa/adminToken.ts` (cached, auto-refreshed).

3. **Cart retrieval** — fetches `GET /admin/carts/{cartId}?fields=*,items.*,metadata` with expanded fields.

4. **Amount validation** — compares `payhere_amount` to the cart's stored `payhere_amount` metadata field. Allows up to 5% mismatch with a warning flag on the order; rejects beyond 5%.

5. **Payment collection setup** — creates a payment collection for the cart if one doesn't exist, then creates a payment session on it.

6. **Shipping method** — adds a shipping method to the cart. This step acquires a Medusa workflow engine lock on the cart (takes approximately 7 seconds to release).

7. **Wait** — sleeps 3 seconds to allow the lock to clear.

8. **Cart completion** — calls `POST /store/carts/{cartId}/complete`.

### 409 / 500 handling

Medusa v2's `completeCartWorkflow` has a known behaviour: it returns a 409 conflict or 500 error even when it successfully creates the order. The webhook handles this with a fallback search:

- On 409 or 500: wait 5 seconds, then search admin orders for the `order_id` in metadata.
- If found: proceed directly to metadata persistence (the order exists, the error was a false failure).
- If not found: wait 130 seconds (allowing the Medusa cart lock TTL of 120 seconds to fully expire), then retry `complete` once more.

9. **Payment marked paid** — calls the Medusa payment collection paid endpoint.

10. **Metadata persistence** — writes full order details directly to the Medusa order via admin API: customer info, delivery address and coordinates, itemised cart, payment amount, and delivery status.

11. **Confirmation email** — sends an order confirmation via Resend. This call is non-blocking (the webhook returns 200 before the email resolves).

---

## Edge Cases

| Scenario | Handling |
|----------|---------|
| Duplicate webhook (PayHere retries) | Early exit in step 1: order found by `order_id` metadata → return 200 immediately |
| Cart already completed before webhook arrives | Same early exit path |
| Medusa returns 409 on `complete` despite creating order | Wait 5s → search admin API → proceed if found |
| Medusa lock not released after 5s search | Wait 130s → retry `complete` |
| `payhere_amount` missing from cart metadata | Flagged as `amount_unverified` in order metadata; order still created |
| Amount mismatch < 5% | Order created; `amount_mismatch: "true"` written to metadata for admin review |
| Amount mismatch > 5% | Webhook returns 400; order not created |
| Payment outside operating hours | Blocked at hash generation (step 2); PayHere redirect never initiates |
| Client submits tampered amount | Rejected at hash generation (step 2); hash will not be issued |
| Invalid merchant ID | Rejected at hash generation with 400 |
| Invalid inbound IPN signature | Rejected at webhook with 400 |
