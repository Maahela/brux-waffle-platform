# Data Model

This document describes the key data structures used across the Brux system. All shapes are derived from the actual code; example JSON reflects real field names and value types.

---

## Medusa Cart

Brux uses the standard Medusa v2 cart with two extensions: the `metadata` field carries the checkout state that Medusa's schema does not model natively, and the cart's `items` array may include line items that correspond to products-with-options whose full option context is stored separately in localStorage.

**Cart metadata shape** — written by the checkout page before PayHere redirect, read by the hash generation and webhook endpoints:

```json
{
  "order_id":        "BRX-1773041476581-6ROY",
  "order_type":      "delivery",
  "customer_name":   "John Doe",
  "customer_email":  "john@example.com",
  "customer_phone":  "+94763433404",
  "delivery_address":"123 Galle Road, Colombo 03",
  "delivery_lat":    "6.898",
  "delivery_lng":    "79.873",
  "distanceKm":      "2.5",
  "payhere_amount":  "2500.00",
  "items":           "[{\"name\":\"Classic Waffle\",\"price\":800,\"quantity\":1,\"hasOptions\":false,\"customWaffle\":false,\"selectedOptions\":[]}]"
}
```

`items` is stored as a JSON-serialised string (not a nested object) because Medusa metadata values must be strings or simple scalars.

`order_type` is either `"delivery"` or `"pickup"`. Pickup orders skip location validation and receive a delivery fee of zero.

---

## Cart Item (localStorage Snapshot)

**File:** `lib/cart/CartContext.tsx`

The `CartItem` interface is the canonical in-memory and localStorage representation of every item in the cart:

```typescript
interface CartItem {
  id: string                   // Medusa product ID (or generated UUID for custom waffles)
  name: string
  price: number                // total unit price in LKR, including option adjustments
  quantity: number
  variantId: string | null     // null for custom waffles
  description?: string
  customWaffle?: boolean       // true for build-your-own waffles
  customWaffleDetails?: {
    base:     { id, name, price }
    toppings: { id, name, price }[]
    sauce:    { id, name, price }
  }
  hasOptions?: boolean         // true if the product uses option groups
  selectedOptions?: {
    groupName:       string
    optionName:      string
    priceAdjustment: number    // LKR delta from base price
  }[]
  productId?: string           // original Medusa product ID (for options items)
}
```

Serialised as JSON under the `brux_cart` localStorage key. The Medusa cart ID (`brux_cart_id`) is stored as a separate key.

---

## Custom Waffle Object

Custom waffles are not Medusa products. They are priced and validated entirely through the `waffle_ingredients` store metadata and never create a Medusa line item.

`customWaffleDetails` shape (stored inside `CartItem`):

```json
{
  "base": {
    "id":    "classic-belgian",
    "name":  "Classic Belgian",
    "price": 800
  },
  "toppings": [
    { "id": "strawberries", "name": "Strawberries", "price": 150 },
    { "id": "nutella",      "name": "Nutella",      "price": 180 }
  ],
  "sauce": {
    "id":    "chocolate-fudge",
    "name":  "Chocolate Fudge",
    "price": 100
  }
}
```

Server-side validation (`POST /api/shop/validate-waffle` and `POST /api/payhere/generate-hash`) re-fetches the ingredient config from Medusa and re-prices the waffle from the stored IDs, rejecting any ingredient not present in the current config.

---

## Product Option Group Structure

**Field:** `product.metadata.optionGroups`

Products that have configurable options (e.g. size, temperature) store their option definitions and price adjustments in Medusa product metadata rather than as Medusa variants. This allows fine-grained pricing per option without creating a variant for every combination.

```json
{
  "optionGroups": [
    {
      "name": "Size",
      "options": [
        { "name": "Regular", "priceAdjustment":   0 },
        { "name": "Large",   "priceAdjustment": 150 }
      ]
    },
    {
      "name": "Temperature",
      "options": [
        { "name": "Hot",  "priceAdjustment":  0 },
        { "name": "Cold", "priceAdjustment": 50 }
      ]
    }
  ]
}
```

`priceAdjustment` is a signed integer in LKR (Sri Lankan Rupees). At hash generation, the server fetches the product from Medusa, reads `optionGroups`, and sums the adjustments for each option the customer selected.

---

## Delivery Zone Brackets

**Field:** `store.metadata.delivery_zones`

```json
[
  { "id": "1", "fromKm": 0, "toKm": 2,  "price": 100 },
  { "id": "2", "fromKm": 2, "toKm": 4,  "price": 200 },
  { "id": "3", "fromKm": 4, "toKm": 7,  "price": 350 },
  { "id": "4", "fromKm": 7, "toKm": 10, "price": 500 }
]
```

All prices are in LKR. The brackets are open on the left and closed on the right (`fromKm` inclusive, `toKm` exclusive is the effective interpretation in the lookup code). A customer at exactly 4.0 km falls into bracket 3 (4–7 km).

The delivery radius (the outermost limit at which delivery is offered) is stored separately:

**Field:** `store.metadata.delivery_radius_km`

```json
7.5
```

Default value if the field is absent: `7.5`. Maximum configurable value: `100`.

---

## Operating Hours Structure

**Field:** `store.metadata.operating_hours`

```json
{
  "opening_hour":     8,
  "closing_hour":     24,
  "store_open":       true,
  "accepting_orders": true
}
```

`opening_hour` and `closing_hour` are integers representing hours in 24-hour format. A `closing_hour` of `24` means the end of the current calendar day (i.e. midnight tonight, not midnight of the next day). Hours are evaluated in the `Asia/Colombo` timezone.

`store_open` and `accepting_orders` are boolean override flags. Setting either to `false` immediately blocks all ordering regardless of the current time, without waiting for the next hour boundary.

---

## Waffle Ingredient Configuration

**Field:** `store.metadata.waffle_ingredients`

```json
{
  "bases": [
    { "id": "classic-belgian", "name": "Classic Belgian", "price": 800 },
    { "id": "chocolate",       "name": "Chocolate",       "price": 900 },
    { "id": "red-velvet",      "name": "Red Velvet",      "price": 950 }
  ],
  "toppings": [
    { "id": "strawberries", "name": "Strawberries", "price": 150 },
    { "id": "banana",       "name": "Banana",       "price": 100 },
    { "id": "oreos",        "name": "Oreos",        "price": 120 },
    { "id": "nutella",      "name": "Nutella",      "price": 180 }
  ],
  "sauces": [
    { "id": "chocolate-fudge", "name": "Chocolate Fudge", "price": 100 },
    { "id": "caramel",         "name": "Caramel",         "price": 100 },
    { "id": "honey",           "name": "Honey",           "price":  80 },
    { "id": "strawberry",      "name": "Strawberry",      "price": 120 }
  ],
  "maxToppings": 3
}
```

All prices are in LKR. `maxToppings` is enforced client-side in the waffle builder UI and server-side in `POST /api/shop/validate-waffle`. An `id` is a stable string key used for validation matching; `name` is the display label.

---

## Order Metadata

**Field:** Written to `order.metadata` via admin API after order creation

```json
{
  "order_id":           "BRX-1773041476581-6ROY",
  "customer_name":      "John Doe",
  "customer_phone":     "+94763433404",
  "customer_email":     "john@example.com",
  "delivery_address":   "123 Galle Road, Colombo 03",
  "order_note":         "Extra sauce please",
  "payhere_amount":     "2500.00",
  "delivery_lat":       "6.898",
  "delivery_lng":       "79.873",
  "items":              "[{\"name\":\"Classic Waffle\",\"price\":800,\"quantity\":1}]",
  "delivery_status":    "preparing",
  "display_status":     "Preparing",
  "amount_mismatch":    "true",
  "amount_unverified":  "true"
}
```

`delivery_status` is the machine-readable status written by the admin dashboard. `display_status` is the human-readable label shown on the customer order tracker. Both are optional and may be absent on newly-created orders. `amount_mismatch` and `amount_unverified` are audit flags written only when applicable.

`items` is serialised as a JSON string for the same reason as cart metadata — Medusa metadata values must be scalar.

---

## localStorage Keys

| Key | Type | Contents |
|-----|------|----------|
| `brux_cart` | JSON string | Array of `CartItem` objects (full cart snapshot) |
| `brux_cart_id` | string | Medusa cart UUID (`cart_01JXXX...`) |
| `brux_customer_token` | string | Medusa customer JWT |
| `brux_user_name` | string | Customer display name |
| `brux_user_email` | string | Customer email address |
| `brux_user_phone` | string | Customer phone number |
| `brux_saved_address` | string | Last-used delivery address (free text) |

`brux_saved_address` is stored locally only and is not synced to Medusa — this is an intentional tradeoff to avoid requiring Medusa's address book feature. On login, the stored profile fields are re-validated against `GET /store/customers/me`; if the token is invalid they are cleared.
