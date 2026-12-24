# TrustPay Integration

This example store (TechStore) shows how a shop accepts TrustPay payments. The shop owner has a TrustPay account turned into a merchant account. Every payment the shop submits is paid into that account, and the account's username is what customers see as the store name.

## How a payment works

1. The customer opens the TrustPay app, generates a 6-digit code (valid for 3 minutes) and types it in at checkout.
2. The store backend sends the code and the amount to TrustPay, authenticated with its merchant key.
3. The customer sees the request in the TrustPay app and confirms or rejects it.
4. TrustPay sends a signed webhook with the result to the store backend, which passes it to the store frontend over WebSocket.

## 1. Merchant setup

1. Create a TrustPay account. Its username is the store name customers see (this example expects `TechStore`).
2. While signed in, call `POST /api/v1/users/me/merchant-key`. It returns `{ "merchantKey": "tpm_...", "storeName": "<username>" }`.
   - The key is shown only once. Calling the endpoint again creates a new key and the old one stops working.
3. Start the store backend with `TRUSTPAY_MERCHANT_KEY=<key>`. Keep the key on the server only, never in browser code.

If you rename the merchant account, update `STORE_NAME` in `backend/server.js` too: the store rejects webhooks whose `storeName` doesn't match.

## 2. Submit the code (store backend -> TrustPay)

`POST https://trustpay-backend-1orv.onrender.com/api/v1/payments/submit-code`

Header:
- `X-Merchant-Key: <merchant key>` (required). The payment goes to the account that owns this key.

JSON body (all fields required):

| Field | Rules |
|---|---|
| `code` | the customer's code, exactly 6 digits |
| `amount` | number in PLN, greater than 0, at most 1,000,000, **at most 2 decimal places** |
| `webhookUrl` | public `http(s)` URL where TrustPay sends the result, e.g. `https://<store-host>/webhook/<correlationId>`. Localhost and private IPs are refused. |
| `webhookSecret` | a new random secret for this payment, 16-255 characters, no spaces at the start or end. TrustPay signs the webhook with it. |

Round the amount to cents before sending: in JavaScript, `129.99 + 89.99` is `219.98000000000002`, which TrustPay rejects. This example uses `Math.round(amount * 100) / 100`.

Responses:
- `200 { "requestId": number }`: the request was created and is waiting for the customer. Save `requestId`; the webhook for this payment carries the same value.
- `400 { "message": string }`: invalid input, an invalid or expired code, or the code belongs to the merchant's own account.
- `401 { "message": string }`: missing or invalid merchant key.
- `429 { "message": string }`: too many wrong codes (5 failures per minute for one code, 10 per minute per merchant).

This example creates `webhookSecret` with `crypto.randomBytes(32)` for each payment and keeps it in memory under the payment's `correlationId`, so there is no shared secret to configure.

## 3. Receive the result (TrustPay -> store backend webhook)

**Note:** TrustPay must be able to reach your webhook URL from the internet. A store running only on localhost never receives webhooks.

`POST <webhookUrl>` with `Content-Type: application/json`, sent after the payment reaches its final status:
- `CONFIRMED`: the customer confirmed; the money is already in the merchant account.
- `REJECTED`: the customer rejected it, or the 3-minute code window passed without a decision (sent within about a minute after that).
- `EXPIRED`: the customer discarded or regenerated the code in the app.

Body (field order may vary):
- `requestId`: the value returned by `submit-code`
- `status`: `CONFIRMED`, `REJECTED` or `EXPIRED`
- `amount`: number with 2 decimal places
- `storeName`: the merchant account's username

Headers:
- `X-Webhook-Timestamp`: Unix time in seconds when this attempt was signed
- `X-Webhook-Signature`: lowercase hex HMAC-SHA256 of `<timestamp>.<raw request body>`, using this payment's `webhookSecret` as the key

Delivery and retries:
- Any `2xx` response counts as delivered. Otherwise TrustPay retries 1, 2, 4, 8 and 16 minutes later (6 attempts in total, 5-second timeout each).
- The same webhook can therefore arrive more than once. Answer quickly, and reply `2xx` to a payment you already processed.

Before trusting a webhook, the store backend checks that:
1. `correlationId` from the URL belongs to a payment it submitted that is still pending;
2. the timestamp is no more than 5 minutes from now (blocks replays of old webhooks);
3. the signature is correct: compute it over the **raw request bytes**, not re-serialized JSON, and compare in constant time;
4. `requestId`, `amount` and `storeName` match what it submitted.

After accepting a webhook, the store backend sends this WebSocket event to the store frontend:
- `type: "PAYMENT_FINALIZED"`, `source: "webhook"`
- `correlationId`, `requestId`, `status`, `amount`, `storeName`, `receivedAt`

Pending payments are kept in memory, so restarting the store backend loses them. Use a database in production.
