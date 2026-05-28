# Stripe Examples

Real commands. Real payments. Zero SDKs.

---

## Setup

```bash
swytchcode get stripe
swytchcode login stripe
```

For `swytchcode login stripe` you need your **Stripe Secret Key** (`sk_test_` for test mode, `sk_live_` for production).

Get it at: `dashboard.stripe.com/apikeys`

---

## Try Without Credentials (Demo Mode)

```bash
swytchcode exec stripe.create_payment --demo
```

This is the fastest way to see what Swytchcode feels like. No account needed.

---

## Create a Payment Intent

```bash
swytchcode add method stripe.create_payment

swytchcode exec stripe.create_payment \
  --body '{"amount":5000,"currency":"usd"}'
```

`amount` is in cents. 5000 = $50.00

Expected: Payment intent object with `status: "requires_payment_method"`

---

## Create a Customer

```bash
swytchcode add method stripe.create_customer

swytchcode exec stripe.create_customer \
  --body '{"email":"customer@example.com","name":"John Doe"}'
```

---

## List Customers

```bash
swytchcode add method stripe.list_customers

swytchcode exec stripe.list_customers \
  --body '{"limit":10}'
```

---

## Common Errors

**`401 Unauthorized`**
→ Run `swytchcode login stripe` with your correct secret key.

**`400 Bad Request`**
→ Check required fields. Amount must be integer (cents). Currency must be 3-letter ISO code.
