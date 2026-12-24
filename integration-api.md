# LDB Integration API

- **Version:** v1
- **Audience:** merchant backend teams
- **Last updated:** 2026-12-23

The LDB Integration API is a server-to-server API for accepting crypto payments
and managing the commercial records around them. Your backend creates a
checkout, sends the payer to the hosted checkout page, and receives signed
webhooks as the payment moves from pending to paid, underpaid, or under review.
`payment.paid` always carries `data.status: "paid"`.

> **Base URLs are placeholders in this draft.** Replace the Sandbox and
> Production hosts below with the final hosts before publishing the docs site.
>
> | Environment | Base URL |
> | --- | --- |
> | Sandbox | `https://api.sandbox.example.com` |
> | Production | `https://api.example.com` |
>
> All endpoint paths in this guide are relative to the base URL and start with
> `/v1`.

**What this API is for**

- Creating checkout sessions for crypto payments.
- Creating and reading customers.
- Reading transactions and their payment attempts, receipts, refunds, and
  timeline.
- Requesting refunds for paid transactions.
- Creating and managing subscription plans, subscribers, and invoices.

**What this API is not for**

- Creating payment links. Payment links are created in the merchant dashboard.
- Managing settlements or bank payouts. Those are admin/operations workflows.
- Creating or revealing API keys. Keys are managed in the merchant dashboard.
- Publishing keys for browser or mobile use. There are no publishable keys and
  the Integration API must never be called from a client device.

## Key concepts

| Term | Meaning |
| --- | --- |
| KYB | Know Your Business verification. Verified merchants are assigned a band. |
| Band B / Band C | Verification bands. API access requires a verified Band B or C merchant; subscriptions require Band C. |
| Checkout | The hosted payment page for a transaction, addressed by `checkout_id` and `checkout_url`. |
| Transaction | The commercial record for an order: amount, fees, VAT, payment status and settlement status. |
| Payment attempt | One way to pay a transaction. It carries the asset, network, deposit address, expected token amount and expiry. |
| Payment receipt | One confirmed inbound payment on the network. A transaction can have several receipts. |
| Subscription plan | A reusable recurring billing definition. |
| Subscriber | A customer enrolled in a plan. |
| Invoice | One billing period for a subscriber. |

A checkout maps to one transaction. A transaction can have one or more payment
attempts, and each attempt can receive one or more payment receipts. Webhooks
report events on transactions, refunds, settlements and subscription invoices.

```mermaid
flowchart LR
    Checkout --> Transaction
    Transaction --> PaymentAttempt["Payment attempts (1..n)"]
    PaymentAttempt --> PaymentReceipt["Payment receipts (1..n)"]
```

## 1. Environments

| Environment | Key prefix | Funding network | Money | Production access |
| --- | --- | --- | --- | --- |
| Sandbox | `ldb_test_` | Base Sepolia testnet | USDC, USDT (testnet) | API key creation requires verified Band B/C |
| Production | `ldb_live_` | Configured mainnet | USDC, USDT (mainnet) | Requires verified Band B/C; re-checked on every request |

Supported assets are USDC and USDT. The checkout response shows the asset and
network for each payment; the payer can switch among the supported options on
the hosted page.

Rules:

- The API key selects the environment. Requests do not carry an `environment`
  field and cannot switch environment.
- Production and Sandbox data, API keys, webhook URLs, and webhook secrets are
  completely separate.
- Sandbox is **not a simulator**. A sandbox payment is a real testnet transfer
  and goes through the same payment processing flow as Production.

## 2. Quickstart

1. **Complete merchant verification.** See [Key concepts](#key-concepts).
2. **Create an API key.** In the merchant dashboard, go to
   **Settings → API keys** and create a key for the environment you want to use.
   Copy the **full key** and the **key id**.
3. **Store the full key as a secret.** The full key is returned at creation;
   store it immediately in a secret manager. It can be revealed later from the
   dashboard with MFA, but do not rely on that for routine use. Never commit it
   or ship it to a browser. The `key_id` is public but should still live with
   your server configuration.
4. **Sign every request.** Use the key id in `X-LDB-Key-Id` and the full key as
   the HMAC key. See [Authentication and request signing](#4-authentication-and-request-signing).
5. **Create a checkout.** Call `POST /v1/checkouts` with an
   `Idempotency-Key` header and a unique `external_reference`.
6. **Send the payer to `checkout_url`.** The hosted page shows the deposit
   address, exact token amount, network, and countdown.
7. **Receive webhooks.** Verify the signature, deduplicate on the
   `X-LDB-Webhook-Id` header (or payload `id`), and update your order.

## 3. API keys

### 3.1 Key format

A full API key has three parts:

```text
ldb_{test|live}_{key_id}_{secret}
```

Example shape (not a real key):

```text
ldb_live_0123456789abcdef_example-secret-value
```

| Part | Example | Public? | Use |
| --- | --- | --- | --- |
| `ldb_test_` / `ldb_live_` | `ldb_live_` | Yes | Environment marker |
| `key_id` | `0123456789abcdef` | Yes | Sent in `X-LDB-Key-Id` |
| `secret` | `example-secret-value` | No | Part of the full HMAC key |

`key_id` is a 16-character hex string. The secret is URL-safe and may contain
`-` and `_`.

Use the **entire** `ldb_...` string as the HMAC key. Do not use only the
`key_id`, and do not use only the secret segment after it.

Do not parse the key to extract the key id. The secret segment may contain
underscores and hyphens. Use the `key_id` value returned by the dashboard or
key list.

### 3.2 One active key per environment

Only one key is active per merchant environment. Creating or rotating a key
revokes the previous active key immediately. There is no overlap window, so
treat rotation as a coordinated cutover:

1. Prepare the deployment that will switch to the new secret.
2. Create the replacement key.
3. Update the secret and redeploy immediately.
4. Verify the new key; the previous key is already invalid.

Because the old key stops working as soon as the new key is created, do not
plan a gradual cutover.

The active key is not scoped to individual endpoints or read-only. It can call
every Integration API endpoint available to your merchant band; subscriptions
require Band C.

### 3.3 Key management

| Action | Where | Notes |
| --- | --- | --- |
| Create key | Merchant dashboard | Full key shown at creation and revealable later; previous active key is revoked |
| List keys | Merchant dashboard | Shows `key_id`, prefix, label, usage, status |
| Reveal key | Merchant dashboard | Production requires MFA |
| Rotate key | Merchant dashboard | Creates a replacement and revokes the old key |
| Revoke key | Merchant dashboard | Takes effect immediately |

Key management is not part of the Integration API.

### 3.4 Key safety

- Store keys in a secret manager or environment variable, never in source code.
- Never expose a key to a browser, mobile app, or public frontend.
- Do not log the full key. Log the `key_id` instead.
- Rotate immediately if a key is exposed.
- Use separate Sandbox and Production keys.
- There are no publishable keys.

## 4. Authentication and request signing

Every request is signed. There is no session cookie and no `Authorization`
header.

### 4.1 Required headers

| Header | Value | Notes |
| --- | --- | --- |
| `X-LDB-Key-Id` | Public `key_id` | The part between the environment prefix and the secret |
| `X-LDB-Timestamp` | Unix seconds | Must be within ±300 seconds of server time |
| `X-LDB-Nonce` | Unique value per HTTP attempt | UUIDv4 or 128-bit random recommended; valid for 600 seconds |
| `X-LDB-Signature` | `v1=<hex HMAC-SHA256>` | Hex digest of the canonical message |

Also send:

```http
Content-Type: application/json
Accept: application/json
```

### 4.2 Canonical message

The signed bytes are exactly:

```text
METHOD
PATH
QUERY
TIMESTAMP
NONCE
<raw request body>
```

There is a newline after `METHOD`, `PATH`, `QUERY`, `TIMESTAMP`, and `NONCE`.
The raw body follows the final newline with no extra newline added.

| Part | Meaning |
| --- | --- |
| `METHOD` | Uppercase HTTP method, e.g. `POST` |
| `PATH` | Request path including `/v1`, no host, e.g. `/v1/checkouts` |
| `QUERY` | Raw query string exactly as sent, or an empty string |
| `TIMESTAMP` | The same value sent in `X-LDB-Timestamp` |
| `NONCE` | The same value sent in `X-LDB-Nonce` |
| body | Exact raw bytes sent in the request |

For a `GET` request the body is empty and `QUERY` is the raw query string
without the leading `?` (for example `limit=20&page=1`). If there is no query
string, `QUERY` is empty.

The signature is:

```text
v1=hex(HMAC-SHA256(full_api_key, canonical_message))
```

### 4.3 Exactness rules

- Sign the bytes you actually send. If you pretty-print JSON after signing, the
  signature will fail.
- Do not hash the body first. The raw body is part of the message.
- Do not sort or re-encode the query string after signing.
- Do not include the scheme or host in `PATH`.
- Use a new nonce and timestamp for every HTTP attempt. A retry of the same
  business operation still needs a fresh signature.
- Reusing a nonce returns `409`, even if the rest of the request is identical.
- The header format accepts one or more `v1=` values to allow key overlap in
  future, but send exactly one `v1=` signature today.

### 4.4 Python

```python
import hashlib
import hmac
import json
import time
import uuid

import requests

API_KEY = "ldb_test_0123456789abcdef_example-secret-value"
KEY_ID = "0123456789abcdef"
BASE_URL = "https://api.sandbox.example.com"

payload = {
    "amount": 10000,
    "currency": "NGN",
    "external_reference": "order-123",
}
body = json.dumps(payload, separators=(",", ":")).encode()
path = "/v1/checkouts"
timestamp = str(int(time.time()))
nonce = uuid.uuid4().hex

message = (
    f"POST\n{path}\n\n{timestamp}\n{nonce}\n".encode() + body
)
signature = "v1=" + hmac.new(
    API_KEY.encode("utf-8"),
    message,
    hashlib.sha256,
).hexdigest()

response = requests.post(
    BASE_URL + path,
    data=body,
    headers={
        "Content-Type": "application/json",
        "Idempotency-Key": "order-123",
        "X-LDB-Key-Id": KEY_ID,
        "X-LDB-Timestamp": timestamp,
        "X-LDB-Nonce": nonce,
        "X-LDB-Signature": signature,
    },
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

### 4.5 Node.js

```js
import { createHmac, randomUUID } from "node:crypto";

const apiKey = process.env.LDB_API_KEY;
const keyId = process.env.LDB_KEY_ID;
const baseUrl = "https://api.sandbox.example.com";

const body = JSON.stringify({
  amount: 10000,
  currency: "NGN",
  external_reference: "order-123",
});
const path = "/v1/checkouts";
const timestamp = Math.floor(Date.now() / 1000).toString();
const nonce = randomUUID();

const message = Buffer.concat([
  Buffer.from(`POST\n${path}\n\n${timestamp}\n${nonce}\n`),
  Buffer.from(body),
]);
const signature =
  "v1=" + createHmac("sha256", apiKey).update(message).digest("hex");

const response = await fetch(baseUrl + path, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": "order-123",
    "X-LDB-Key-Id": keyId,
    "X-LDB-Timestamp": timestamp,
    "X-LDB-Nonce": nonce,
    "X-LDB-Signature": signature,
  },
  body,
});
console.log(await response.json());
```

### 4.6 Go

```go
package main

import (
    "bytes"
    "crypto/hmac"
    "crypto/rand"
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    "net/http"
    "os"
    "time"
)

func main() {
    apiKey := os.Getenv("LDB_API_KEY")
    keyID := os.Getenv("LDB_KEY_ID")
    body := []byte(`{"amount":10000,"currency":"NGN","external_reference":"order-123"}`)
    path := "/v1/checkouts"
    timestamp := fmt.Sprintf("%d", time.Now().Unix())
    nonceBytes := make([]byte, 16)
    if _, err := rand.Read(nonceBytes); err != nil {
        panic(err)
    }
    nonce := hex.EncodeToString(nonceBytes)

    prefix := fmt.Sprintf("POST\n%s\n\n%s\n%s\n", path, timestamp, nonce)
    mac := hmac.New(sha256.New, []byte(apiKey))
    mac.Write(append([]byte(prefix), body...))
    signature := "v1=" + hex.EncodeToString(mac.Sum(nil))

    req, _ := http.NewRequest("POST", "https://api.sandbox.example.com"+path, bytes.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Idempotency-Key", "order-123")
    req.Header.Set("X-LDB-Key-Id", keyID)
    req.Header.Set("X-LDB-Timestamp", timestamp)
    req.Header.Set("X-LDB-Nonce", nonce)
    req.Header.Set("X-LDB-Signature", signature)

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()
    fmt.Println(resp.Status)
}
```

### 4.7 PHP

```php
<?php
$apiKey = getenv('LDB_API_KEY');
$keyId = getenv('LDB_KEY_ID');
$body = '{"amount":10000,"currency":"NGN","external_reference":"order-123"}';
$path = '/v1/checkouts';
$timestamp = (string) time();
$nonce = bin2hex(random_bytes(16));

$message = "POST\n{$path}\n\n{$timestamp}\n{$nonce}\n" . $body;
$signature = 'v1=' . hash_hmac('sha256', $message, $apiKey);

$ch = curl_init('https://api.sandbox.example.com' . $path);
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_POSTFIELDS => $body,
    CURLOPT_HTTPHEADER => [
        'Content-Type: application/json',
        'Idempotency-Key: order-123',
        "X-LDB-Key-Id: {$keyId}",
        "X-LDB-Timestamp: {$timestamp}",
        "X-LDB-Nonce: {$nonce}",
        "X-LDB-Signature: {$signature}",
    ],
    CURLOPT_RETURNTRANSFER => true,
]);
echo curl_exec($ch);
```

### 4.8 cURL / shell

```bash
body='{"amount":10000,"currency":"NGN","external_reference":"order-123"}'
timestamp="$(date +%s)"
nonce="$(uuidgen | tr -d '-')"
signature="v1=$({ printf 'POST\n/v1/checkouts\n\n%s\n%s\n' "$timestamp" "$nonce"; \
  printf '%s' "$body"; } \
  | openssl dgst -sha256 -hmac "$LDB_API_KEY" -hex \
  | sed 's/^.* //')"

curl -sS -X POST "$LDB_API_BASE_URL/v1/checkouts" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-123" \
  -H "X-LDB-Key-Id: $LDB_KEY_ID" \
  -H "X-LDB-Timestamp: $timestamp" \
  -H "X-LDB-Nonce: $nonce" \
  -H "X-LDB-Signature: $signature" \
  --data-raw "$body"
```

`uuidgen` is Unix-only. On other platforms, use a UUIDv4 or a 128-bit random
value. The shell must preserve the exact body bytes between signing and sending.

### 4.9 Authentication errors

| HTTP | Message | Cause |
| --- | --- | --- |
| `401` | `Missing authentication headers` | At least one of the four signed-request headers is missing |
| `401` | `Invalid API key` | Key id is unknown or revoked |
| `401` | `Invalid request signature` | The HMAC does not match the exact request bytes |
| `401` | `Request timestamp outside tolerance` | Timestamp is more than 300 seconds from server time |
| `403` | `Merchant account is suspended` | The merchant is suspended |
| `403` | `Live API access requires a verified Band B or C merchant` | Production key used by an ineligible merchant |
| `409` | `Request nonce already used` | Nonce was consumed within the last 600 seconds |

### 4.10 Common signing mistakes

| Mistake | Fix |
| --- | --- |
| Using `key_id` as the HMAC key | Use the full `ldb_...` key |
| Using only the secret segment | Use the full `ldb_...` key |
| Hashing the body before signing | Sign the raw body directly |
| Signing pretty-printed JSON but sending minified JSON | Sign the exact bytes sent |
| Including the host in `PATH` | Use `/v1/...` only |
| Re-encoding the query string | Sign the raw query string |
| Reusing a nonce on retry | Generate a fresh nonce and timestamp |
| Sending `Authorization: Bearer` | Send the four signed-request headers instead |

## 5. Request and response conventions

### 5.1 Content type

- Send `Content-Type: application/json` for request bodies.
- Send `Accept: application/json`.
- Use UTF-8.
- All responses are JSON, including errors.

### 5.2 Success envelope

```json
{
  "status": "success",
  "status_code": 200,
  "message": "Checkout fetched successfully",
  "data": {}
}
```

### 5.3 Paginated envelope

```json
{
  "status": "success",
  "status_code": 200,
  "message": "Transactions fetched successfully",
  "metadata": {
    "page": 1,
    "pages": 1,
    "limit": 20,
    "total": 1,
    "count": 1
  },
  "data": []
}
```

### 5.4 Error envelope

```json
{
  "status": "failure",
  "status_code": 409,
  "message": "A request with this key is still in progress"
}
```

Validation errors return `422` with an `errors` array of human-readable strings;
each entry names the failing field and the reason:

```json
{
  "status": "failure",
  "status_code": 422,
  "message": "Validation Errors",
  "errors": [
    "amount input should be greater than 0",
    "email value is not a valid email address"
  ]
}
```

`422` means a request field failed validation. `400` means the request could not
be processed (for example a missing required header or a broken business rule).
See [HTTP errors](#10-http-errors).

### 5.5 Idempotency

`POST /v1/checkouts`, `POST /v1/refunds`, and `POST /v1/subscription-plans`
require an `Idempotency-Key` header.

| Rule | Behaviour |
| --- | --- |
| Scope | Merchant + environment + key; the operation is part of the fingerprint |
| Key format | Up to 128 characters; use a stable value such as your order id or a UUID |
| Same key, same operation, byte-identical body, completed | Replays the stored status code and response body |
| Same key, different body or different endpoint | `409`; send a new key |
| Same key while the first request is still running | `409`; wait and retry with the same key |
| Same key after a failed request | Key is released; the retry runs the request again |
| Missing header or key longer than 128 characters | `400` |
| Retention | 24 hours |

Only successful responses are stored. If a request fails, its key is released
so you can retry the same request with the same key.

The fingerprint covers the operation and raw body byte-for-byte: changing JSON
spacing, field order, any value, or the endpoint counts as a different request
and returns `409`. Do not reuse one key for different operations.

A `409` that says a request with the key is still in progress is transient:
wait briefly and retry with the same key. A request that never completes
releases its key after 60 seconds. A `409` for a different request is final for
that key: send a new key.

Use a stable business key such as your order id. On retries, reuse the same
`Idempotency-Key` but generate a new nonce, timestamp, and signature.

`external_reference` on a checkout is also unique per merchant and environment.
Reusing it with the same amount and currency returns `201` with the existing
checkout and its current state instead of creating a second transaction, even
if that checkout has expired. An expired checkout is not payable. Reusing the
reference with a different amount or currency returns `409`. To retry an
expired checkout, send a new `external_reference` (for example
`order-123-2`) and a new `Idempotency-Key`; this creates a new transaction.

### 5.6 Pagination

- `page` defaults to `1`.
- `limit` defaults to `20` and is capped at `100` on every list endpoint.
- Lists return newest first.
- Use `metadata.page`, `metadata.pages`, `metadata.total`, and
  `metadata.count`.

### 5.7 Money units

Requests send fiat amounts as whole numbers in minor units (for example
`10000` = 100.00 NGN). Responses use decimal strings in major units, with these
exceptions:

| Field | Type | Unit and format |
| --- | --- | --- |
| Request amounts (`checkout.amount`, `refund.amount`, plan `amount`) | integer | Fiat minor units |
| Response fiat amounts (refund `amount`, plan `amount`, invoice `amount`, customer `paid_volume`, `fee_total`, `vat_amount`, `net_amount`, webhook money fields) | string | Decimal fiat major units, e.g. `"100.00"` |
| Checkout, transaction and customer `amount` | object | `{"amount": "100.00", "currency": "NGN"}` |
| Refund `funded_amount` and `outstanding_amount` | integer | Fiat minor units |
| Token amounts (`expected_amount`, `received_amount`, `remaining_amount`, receipt `amount`) | string | Decimal token units, precision from the asset |
| `rate` | string | Fiat per token (decimal string) |

- NGN is the supported fiat currency.
- Token precision comes from the asset. Do not assume 6 or 18 decimals; read the
  `asset` object on the checkout.
- `fee_total` excludes VAT. Payment and settlement webhooks carry `vat_amount`
  separately, and `net_amount = amount - fee_total - vat_amount`.

### 5.8 Time and identifiers

- Resource ids are UUIDs unless stated otherwise.
- Response timestamps are ISO 8601 strings with a UTC offset.
- Signing timestamps are Unix seconds.
- Transaction, refund, and settlement references and webhook event ids are
  opaque strings (for example `TRAP2026K7Q2MZ`, `RF2026K7Q2MZ`,
  `ST2026K7Q2MZ`, `evt_...`). Do not parse them or rely on a fixed format.

### 5.9 Rate limiting

The Integration API allows **70 requests per minute per client IP** across
`/v1`. Exceeding it returns `429` with a `Retry-After` header giving the number
of seconds to wait before retrying. Respect `Retry-After` and implement
exponential backoff; do not retry aggressively.

### 5.10 Retries

- Retry `429`, `5xx`, and network/timeout errors with backoff. For mutating
  requests, reuse the same `Idempotency-Key`.
- Do not retry `400`, `401`, `403`, `404`, or `422` without fixing the request.
- A `409` saying the same idempotency key is still in progress is transient:
  wait briefly and retry with the same key. Other `409` responses are conflicts
  (for example a different body); do not retry them without changing the
  request.
- Generate a fresh nonce, timestamp, and signature for every HTTP attempt.

## 6. Hosted checkout

### 6.1 Flow

1. Your backend calls `POST /v1/checkouts`.
2. LDB creates a transaction and a payment attempt, locks a rate, allocates a
   deposit address, and returns `checkout_url`.
3. Your backend redirects the payer to `checkout_url`.
4. The payer sends the exact token amount on the specified network.
5. LDB detects and confirms the deposit, updates the transaction, and sends a
   webhook.
6. Your backend updates the order from the webhook or by polling
   `GET /v1/checkouts/{checkout_id}`.

The payment window defaults to 30 minutes from checkout creation. The token
amount and rate are fixed when the checkout is created. Each checkout gets its
own deposit address; switching asset within the same network keeps the address,
and a different network gets a new address.

### 6.2 Checkout states and payment status

| `state` | Meaning |
| --- | --- |
| `waiting` | Waiting for the payer |
| `success` | Paid or overpaid |
| `partial` | Underpaid so far |
| `under_review` | Funds received but held for review (wrong asset or late payment) |
| `session_expired` | The payment window expired with no confirmed funds |
| `failed` | The payment failed |

Payment status flow:

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> paid: confirmed total equals expected
    pending --> overpaid: confirmed total exceeds expected
    pending --> underpaid: confirmed total is below expected
    pending --> under_review: wrong asset, late payment or replaced attempt
    pending --> expired: payment window ends with no confirmed funds
    pending --> failed: payment fails
    underpaid --> paid: top-up completes payment
    underpaid --> overpaid: top-up exceeds expected
    under_review --> paid: review clears full amount
    under_review --> overpaid: review clears amount above expected
    under_review --> underpaid: review clears partial amount
    under_review --> failed: review rejects funds
```

Rules for payment status:

- The quoted token amount must be matched exactly. There is no tolerance: a
  confirmed total below `expected_amount` is `underpaid`; a total above it is
  `overpaid`.
- Partial payments can be topped up by further transfers. Each confirmed receipt
  recalculates the total. `payment.underpaid` is sent whenever a receipt leaves
  the total short, so it can be sent more than once before `payment.paid`.
- A checkout that has received any confirmed funds does not become
  `session_expired`. When the payment window ends, its attempt is closed and
  the payment stays `underpaid` (`partial`). Confirmed funds remain recorded on
  the transaction and are not automatically refunded. The shortfall is handled
  through LDB support; contact support to resolve it or request a refund. Do
  not ask the payer to send to the expired address. A transfer that arrives
  after the window is held as `under_review` (see below). A checkout with no
  confirmed funds becomes `expired` when the payment window ends (`expires_at`)
  and sends `payment.expired`.
- Creating a new checkout does not automatically move confirmed funds from an
  earlier underpaid transaction to the new one. Contact LDB support if a
  previous partial payment needs to be applied or refunded.
- Payments that arrive after the payment window, in the wrong asset, or against
  a replaced attempt are held as `under_review` and are not applied
  automatically. LDB reviews them:
  - cleared: the funds count toward the payment and the status becomes `paid`,
    `overpaid`, or `underpaid` according to the total; `payment.paid` (with
    payload `status: paid`) or `payment.underpaid` is sent for the resulting
    status;
  - held: the payment stays `under_review`;
  - rejected: the payment becomes `failed` and `payment.failed` is sent.
- LDB does not automatically convert or refund funds held for review. Contact
  LDB support for a status update or to resolve held or rejected funds.
- No webhook event is sent for `cancelled` payment statuses.
- A duplicate network notification for the same transfer is ignored; a transfer
  is counted once.
- If the confirmed total exceeds the expected amount, the excess above the
  amount owed is handled separately by LDB, is not part of the payment, and
  requires no merchant action. Contact LDB support if you need the excess
  reviewed or returned.
- `payment.paid` means the amount owed is fully covered; fulfil now. The event
  always carries `status: paid`. There is no separate `payment.overpaid` event.
  A further transfer after the amount owed is covered does not send another
  fulfilment event.

When to fulfil:

| Webhook / status | Fulfil? |
| --- | --- |
| `payment.paid` | Yes — payload `status` is always `paid` |
| `payment.underpaid` | No — wait for top-up |
| `payment.under_review` | No — wait for LDB review |
| `payment.failed` | No |
| `payment.expired` | No |
| `cancelled` | No |

Fetch `GET /v1/checkouts/{checkout_id}` or `GET /v1/transactions/{transaction_id}`
to confirm the current state before fulfilling if you are unsure.

### 6.3 What the payer sees

The hosted page shows:

- merchant name;
- fiat amount;
- token amount and network;
- deposit address;
- countdown to expiry;
- payment status.

The payer chooses the asset from the supported payment options shown on the
public checkout page; switching to another asset recalculates the token amount
and payment window.

### 6.4 What the Integration API does not return

- QR payloads. Generate the QR from `deposit_address` on your own frontend if
  needed.
- Chain confirmation counts.
- Fee breakdowns. Only `fee_total` is exposed.
- Internal ids beyond the ids documented here.

### 6.5 Embedded checkout

If the merchant is eligible for embedded checkout, the checkout response
includes `allowed_origins`. Use it to decide whether the hosted checkout may be
framed:

- Non-empty list: these origins may embed the checkout.
- Empty list: the checkout must not be embedded; redirect the payer instead.

Allowed origins are configured per merchant and environment in the merchant
dashboard (up to 20 origins). Embedded checkout requires an active, verified
Band B or C merchant; `allowed_origins` is empty when the merchant is not
eligible or has not configured any origins.

## 7. Endpoint reference

All endpoints require signed authentication. All paths are relative to the base
URL and begin with `/v1`.

| Group | Method | Path | Purpose |
| --- | --- | --- | --- |
| Account | `GET` | `/v1/account` | Verify signing and read the authenticated account and key identity |
| Checkouts | `POST` | `/v1/checkouts` | Create a checkout |
| Checkouts | `GET` | `/v1/checkouts/{checkout_id}` | Read checkout state |
| Customers | `POST` | `/v1/customers` | Create a customer |
| Customers | `GET` | `/v1/customers` | List customers |
| Customers | `GET` | `/v1/customers/{customer_id}` | Customer detail |
| Customers | `PATCH` | `/v1/customers/{customer_id}` | Update a customer |
| Transactions | `GET` | `/v1/transactions` | List transactions |
| Transactions | `GET` | `/v1/transactions/{transaction_id}` | Transaction detail |
| Refunds | `POST` | `/v1/refunds` | Request a refund |
| Refunds | `GET` | `/v1/refunds` | List refunds |
| Refunds | `GET` | `/v1/refunds/{refund_id}` | Refund detail |
| Plans | `POST` | `/v1/subscription-plans` | Create a plan |
| Plans | `GET` | `/v1/subscription-plans` | List plans |
| Plans | `GET` | `/v1/subscription-plans/{plan_id}` | Plan detail |
| Plans | `PATCH` | `/v1/subscription-plans/{plan_id}` | Update a plan |
| Subscribers | `POST` | `/v1/subscribers` | Create a subscriber |
| Subscribers | `GET` | `/v1/subscribers` | List subscribers |
| Subscribers | `GET` | `/v1/subscribers/{subscriber_id}` | Subscriber detail |
| Subscribers | `PATCH` | `/v1/subscribers/{subscriber_id}` | Pause, resume, or cancel |
| Subscribers | `POST` | `/v1/subscribers/{subscriber_id}/remind` | Send the latest pending invoice reminder |
| Invoices | `GET` | `/v1/subscription-invoices` | List invoices |
| Invoices | `GET` | `/v1/subscription-invoices/{invoice_id}` | Invoice detail |
| Invoices | `POST` | `/v1/subscription-invoices/{invoice_id}/checkout` | Create a checkout for a pending invoice |

### 7.1 Checkouts

#### `POST /v1/checkouts`

Creates a transaction and payment attempt. Requires `Idempotency-Key`.

Request body:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `amount` | integer | Yes | Fiat minor units, greater than 0 |
| `currency` | string | No | Defaults to `NGN`; NGN is the supported currency |
| `description` | string | No | Max 500 characters |
| `external_reference` | string | No | Max 128; unique per merchant + environment. A duplicate with the same amount and currency returns `201` with the existing checkout; a different amount or currency returns `409` (see [Idempotency](#55-idempotency)) |
| `return_url` | string | No | Max 2048; absolute HTTP(S) URL. HTTPS is required except for `http://localhost` and `http://127.0.0.1` |
| `metadata` | object | No | Free-form JSON stored on the transaction and returned in checkout responses |
| `customer` | object | No | Optional customer attached to the checkout |
| `customer.email` | string | No | Valid email |
| `customer.name` | string | No | Max 255 characters |
| `customer.reference` | string | No | Max 128; customer external reference |

Example request:

```json
{
  "amount": 10000,
  "currency": "NGN",
  "description": "Order 123",
  "external_reference": "order-123",
  "return_url": "https://merchant.example.com/orders/order-123/complete",
  "metadata": { "order_id": "order-123" },
  "customer": {
    "email": "payer@example.com",
    "name": "Ada Example",
    "reference": "customer-123"
  }
}
```

Response `201`:

| Field | Type | Meaning |
| --- | --- | --- |
| `checkout_id` | UUID | Checkout id |
| `transaction_id` | UUID | Commercial transaction id |
| `checkout_url` | string | Hosted checkout URL |
| `public_token` | string | Opaque payer token |
| `state` | string | `waiting`, `success`, `partial`, `under_review`, `session_expired`, `failed` |
| `allowed_origins` | array | Origins allowed to embed the checkout; empty means no embedding |
| `merchant_name` | string | Display name |
| `amount` | object | `{ "amount": "100.00", "currency": "NGN" }` |
| `fee_total` | string | Platform fee in major units |
| `payment_status` | string | Commercial payment status |
| `method` | string | `crypto` today |
| `asset` | object or null | `symbol`, `decimals`, `chain_id`, `network`, `contract_address` |
| `deposit_address` | string or null | Address the payer must fund |
| `expected_amount` | string | Exact token amount |
| `received_amount` | string | Confirmed token amount so far |
| `remaining_amount` | string | Token amount still required |
| `rate` | string | Fiat per token |
| `expires_at` | ISO 8601 | Payment window expiry |
| `description` | string or null | Checkout description |
| `external_reference` | string or null | Your reference |
| `return_url` | string or null | Your return URL, passed through from the create request |
| `metadata` | object | Free-form JSON from the create request (`{}` when not supplied) |

Example response:

```json
{
  "status": "success",
  "status_code": 201,
  "message": "Checkout created successfully",
  "data": {
    "checkout_id": "6f1c2b7e-6d3a-4e8b-9a1f-2c3d4e5f6a7b",
    "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    "checkout_url": "https://checkout.example.com/pay/opaque-token",
    "public_token": "opaque-token",
    "state": "waiting",
    "allowed_origins": [],
    "merchant_name": "Example Merchant",
    "amount": { "amount": "100.00", "currency": "NGN" },
    "fee_total": "3.30",
    "payment_status": "pending",
    "method": "crypto",
    "asset": {
      "symbol": "USDC",
      "decimals": 6,
      "chain_id": 84532,
      "network": "Base Sepolia",
      "contract_address": "0x036CbD53842c5426634e7929541eC2318f3dCF7e"
    },
    "deposit_address": "0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063",
    "expected_amount": "0.066667",
    "received_amount": "0.000000",
    "remaining_amount": "0.066667",
    "rate": "1500.000000000000000000",
    "expires_at": "2026-11-30T12:30:00+00:00",
    "description": "Order 123",
    "external_reference": "order-123",
    "return_url": "https://merchant.example.com/orders/order-123/complete",
    "metadata": { "order_id": "order-123" }
  }
}
```

Errors:

| HTTP | Meaning |
| --- | --- |
| `400` | Invalid amount, unsupported currency, missing `Idempotency-Key` |
| `401` / `403` | Authentication or merchant eligibility failure |
| `409` | Idempotency conflict, or duplicate `external_reference` with a different amount or currency |
| `422` | Request validation failure |
| `502` | Deposit address allocation failed |
| `503` | No asset/rate available |

#### `GET /v1/checkouts/{checkout_id}`

Returns the same checkout payload. Use it to poll when webhooks are delayed.
Poll with backoff; do not poll aggressively.

### 7.2 Customers

#### `POST /v1/customers`

Request body:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `email` | string | No | Valid email; at least one of email, name, or external reference is required |
| `name` | string | No | Max 255 |
| `external_reference` | string | No | Max 128; unique per merchant + environment |
| `metadata` | object | No | Free-form JSON |

Response `201`:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Customer id |
| `email` | string or null | Customer email |
| `name` | string or null | Customer name |
| `external_reference` | string or null | Your reference |
| `metadata` | object | Free-form JSON |
| `created_at` | ISO 8601 | When the customer was created |

Errors: `400` when no identifying field is supplied; `409` when the external
reference already exists.

Example `data` in the `201` response:

```json
{
  "id": "8c9d1e2f-3a4b-4c5d-9e0f-1a2b3c4d5e6f",
  "email": "payer@example.com",
  "name": "Ada Example",
  "external_reference": "customer-123",
  "metadata": {},
  "created_at": "2026-11-30T12:00:00+00:00"
}
```

#### `GET /v1/customers`

Query parameters:

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `search` | string | — | Searches email, name, and external reference |
| `page` | integer | `1` | Page number |
| `limit` | integer | `20` | Page size; max `100` |

#### `GET /v1/customers/{customer_id}`

Returns the customer plus:

| Field | Type | Meaning |
| --- | --- | --- |
| `paid_volume` | string | Total amount of paid or overpaid transactions, fiat major units |
| `transaction_count` | integer | Number of transactions for the customer |
| `subscription_count` | integer | Number of subscriptions for the customer |
| `transactions` | array | 10 most recent transactions: `id`, `reference`, `amount` object, `payment_status`, `created_at`, `paid_at` |

Example `data` in the `200` response:

```json
{
  "id": "8c9d1e2f-3a4b-4c5d-9e0f-1a2b3c4d5e6f",
  "email": "payer@example.com",
  "name": "Ada Example",
  "external_reference": "customer-123",
  "metadata": {},
  "created_at": "2026-11-30T12:00:00+00:00",
  "paid_volume": "100.00",
  "transaction_count": 1,
  "subscription_count": 0,
  "transactions": [
    {
      "id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
      "reference": "TRAP2026K7Q2MZ",
      "amount": { "amount": "100.00", "currency": "NGN" },
      "payment_status": "paid",
      "created_at": "2026-11-30T12:00:00+00:00",
      "paid_at": "2026-11-30T12:05:00+00:00"
    }
  ]
}
```

#### `PATCH /v1/customers/{customer_id}`

Request body (all optional): `email`, `name`, `metadata`. `external_reference`
is immutable.

### 7.3 Transactions

#### `GET /v1/transactions`

Query parameters:

| Parameter | Type | Meaning |
| --- | --- | --- |
| `page` | integer | Default `1` |
| `limit` | integer | Default `20`; max `100` |
| `payment_status` | string | Filter by payment status |
| `source` | string | `api`, `payment_link`, `subscription`, `widget`, `dashboard`. |
| `search` | string | Max 128 |
| `external_reference` | string | Exact match; max 128 |
| `created_from` | ISO 8601 | Lower bound |
| `created_to` | ISO 8601 | Upper bound |

Each item contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Transaction id |
| `reference` | string | LDB transaction reference |
| `external_reference` | string or null | Your reference |
| `description` | string or null | Description |
| `amount` | object | `{"amount": "100.00", "currency": "NGN"}` |
| `fee_total` | string | Platform fee, fiat major units (excludes VAT) |
| `source` | string | `api`, `payment_link`, `subscription`, `widget`, or `dashboard` |
| `source_label` | string or null | Label for the source |
| `payment_status` | string | Payment status; see [Payment statuses](#91-payment-statuses) |
| `settlement_status` | string | Settlement status; see [Settlement statuses](#94-settlement-statuses) |
| `review_state` | string | `none`, `flagged`, `held`, `rejected`, or `cleared` |
| `created_at` | ISO 8601 | When the transaction was created |
| `paid_at` | ISO 8601 or null | When the payment completed |
| `asset` | object or null | `symbol`, `network`, `chain_id` |
| `expected_amount` | string or null | Expected token amount |

Example `data` item (list responses wrap items in the paginated envelope in
[§5.3](#53-paginated-envelope)):

```json
{
  "id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "reference": "TRAP2026K7Q2MZ",
  "external_reference": "order-123",
  "description": "Order 123",
  "amount": { "amount": "100.00", "currency": "NGN" },
  "fee_total": "3.30",
  "source": "api",
  "source_label": null,
  "payment_status": "paid",
  "settlement_status": "unsettled",
  "review_state": "none",
  "created_at": "2026-11-30T12:00:00+00:00",
  "paid_at": "2026-11-30T12:05:00+00:00",
  "asset": { "symbol": "USDC", "network": "Base Sepolia", "chain_id": 84532 },
  "expected_amount": "0.066667"
}
```

#### `GET /v1/transactions/{transaction_id}`

Returns the item plus:

| Field | Type | Meaning |
| --- | --- | --- |
| `attempts` | array | Each attempt: `method`, `asset` (object or null), `expected_amount`, `expires_at` |
| `receipts` | array | Each receipt: `id`, `amount` (token units), `currency`, `provider_reference`, `status`, `block_timestamp` |
| `refunds` | array | Each refund: `id`, `reference`, `amount` (fiat major units), `status` |
| `timeline` | array | Each entry: `from_status`, `to_status`, `note`, `at` |

Example `data` in the `200` response (same item as above, plus):

```json
{
  "attempts": [
    {
      "method": "crypto",
      "asset": { "symbol": "USDC", "network": "Base Sepolia", "chain_id": 84532 },
      "expected_amount": "0.066667",
      "expires_at": "2026-11-30T12:30:00+00:00"
    }
  ],
  "receipts": [
    {
      "id": "2b3c4d5e-6f7a-8b9c-0d1e-2f3a4b5c6d7e",
      "amount": "0.066667",
      "currency": "USDC",
      "provider_reference": "0x9f1c2b7e6d3a4e8b9a1f2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8c9d0e1f2a3b4c5",
      "status": "confirmed",
      "block_timestamp": "2026-11-30T12:04:00+00:00"
    }
  ],
  "refunds": [],
  "timeline": [
    { "from_status": null, "to_status": "initiated", "note": null, "at": "2026-11-30T12:00:00+00:00" },
    { "from_status": "initiated", "to_status": "payment_received", "note": "0.066667 USDC", "at": "2026-11-30T12:04:00+00:00" },
    { "from_status": "payment_received", "to_status": "paid", "note": null, "at": "2026-11-30T12:05:00+00:00" }
  ]
}
```

### 7.4 Refunds

Refunds are requested by the merchant for a paid transaction that has not been
settled. Refunds through this API are pre-settlement only: the money has not yet
been paid out to the merchant. Post-settlement refunds go through support.

Refunds are not automatic and are not paid out through the API. After you submit
a refund request, LDB reviews it. If approved, LDB sends the refund outside the
system, records the transaction hash to complete it, and updates the refund.
The refund status changes to `completed` when the payout is recorded.

You can request multiple partial refunds for the same transaction as long as
the total does not exceed the original transaction amount. For an overpaid
transaction, the API refund is limited to the original transaction amount;
contact LDB support about returning any excess above that amount.

Refunds are paid in the same asset and network as the original payment. The
request takes a fiat amount and a destination address; no new exchange rate is
applied. The token amount paid out is proportional to the tokens received on
the original payment:

```text
refund tokens = refund amount / original transaction amount * coins received
```

#### `POST /v1/refunds`

Requires `Idempotency-Key`.

Request body:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `transaction_id` | UUID | Yes | Must belong to the merchant and environment; must be paid or overpaid and not settled or batched |
| `amount` | integer | Yes | Fiat minor units, greater than 0, within the refundable balance |
| `reason` | string | Yes | `overpayment`, `commercial_dispute`, `wrong_asset`, `duplicate`, `other` |
| `destination_address` | string | Yes | 10–128 characters; use a valid address on the original payment's network |

Every reason starts in `processing`; there is no separate approval step for the
merchant. All refund requests are reviewed by LDB.

Response `201`:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Refund id |
| `reference` | string | LDB refund reference |
| `transaction_id` | UUID | Parent transaction |
| `amount` | string | Refund amount in fiat major units |
| `currency` | string | Fiat currency |
| `status` | string | `processing`, `completed`, or `rejected` |
| `reason` | string | Refund reason |
| `asset_id` | UUID or null | Refund asset id (same as the original payment) |
| `asset` | string or null | Refund asset symbol |
| `chain_id` | UUID or null | Chain record id |
| `network` | string or null | Network name |
| `destination_address` | string or null | Payout address you supplied |
| `settlement_phase` | string | `pre_settlement` for refunds created through this API |
| `recovery_status` | string | Recovery state for post-settlement refunds; `not_applicable` here |
| `funded_amount` | integer | Funded amount, fiat minor units |
| `outstanding_amount` | integer | Outstanding amount, fiat minor units |
| `failure_note` | string or null | Generic failure note when a refund fails |
| `created_at` | ISO 8601 | When you requested the refund |
| `completed_at` | ISO 8601 or null | When the refund completed |

Refund statuses:

| Status | Meaning |
| --- | --- |
| `processing` | Request received; awaiting LDB review or payout |
| `completed` | Refund paid out and recorded |
| `rejected` | LDB declined the request |

`refund.updated` is sent when a refund reaches `completed`.

Errors: `404` for an unknown transaction; `400` for a non-refundable
transaction or an amount above the refundable balance; `409` for a settled
transaction, a batched transaction, or an idempotency conflict.

Example `data` in the `201` response:

```json
{
  "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
  "reference": "RF2026K7Q2MZ",
  "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "amount": "5.00",
  "currency": "NGN",
  "status": "processing",
  "reason": "overpayment",
  "asset_id": "7c1c2b7e-6d3a-4e8b-9a1f-2c3d4e5f6a7b",
  "asset": "USDC",
  "chain_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
  "network": "Base Sepolia",
  "destination_address": "0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063",
  "settlement_phase": "pre_settlement",
  "recovery_status": "not_applicable",
  "funded_amount": 0,
  "outstanding_amount": 500,
  "failure_note": null,
  "created_at": "2026-11-30T12:20:00+00:00",
  "completed_at": null
}
```

#### `GET /v1/refunds`

Returns a paginated list of the merchant's refunds, newest first.

Query parameters: `page` (default `1`), `limit` (default `20`, max `100`), and
`refund_status` (status filter). Note the parameter name is `refund_status`, not
`status`.

#### `GET /v1/refunds/{refund_id}`

Returns one refund.

### 7.5 Subscription plans

Subscriptions require verified Band C. A newly created plan starts in `draft`;
set it to `active` before creating subscribers.

#### `POST /v1/subscription-plans`

Requires `Idempotency-Key`.

Request body:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | 1–200 characters |
| `amount` | integer | Yes | Fiat minor units, greater than 0 |
| `interval` | string | Yes | `weekly`, `monthly`, `quarterly`, `yearly` |
| `currency` | string | No | Defaults to `NGN` |
| `description` | string | No | Max 500 |
| `access_days` | integer | No | 1–3650 |

Response `201`:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Plan id |
| `slug` | string | Public plan slug |
| `name` | string | Plan name |
| `description` | string or null | Plan description |
| `amount` | string | Recurring amount, fiat major units |
| `currency` | string | Fiat currency |
| `interval` | string | `weekly`, `monthly`, `quarterly`, or `yearly` |
| `access_days` | integer or null | Extra access days after each paid period |
| `status` | string | `draft`, `active`, `paused`, or `archived` |
| `created_at` | ISO 8601 | When the plan was created |

`access_days`, when set, adds extra days of access after each paid billing
period. If it is not set, access ends at the end of the billing period.

Errors: `400` for an invalid amount or missing/invalid `Idempotency-Key`; `403`
when the merchant is not Band C; `409` for an idempotency conflict; `422` for
validation.

Example `data` in the `201` response:

```json
{
  "id": "5f6a7b8c-9d0e-4f1a-2b3c-4d5e6f7a8b9c",
  "slug": "pro-monthly",
  "name": "Pro Monthly",
  "description": "Pro plan billed monthly",
  "amount": "20.00",
  "currency": "NGN",
  "interval": "monthly",
  "access_days": null,
  "status": "draft",
  "created_at": "2026-11-30T12:00:00+00:00"
}
```

#### `GET /v1/subscription-plans`

Query parameters: `plan_status` (`draft`, `active`, `paused`, `archived`),
`page`, and `limit` (default `20`, max `100`).

#### `GET /v1/subscription-plans/{plan_id}`

Returns one plan.

#### `PATCH /v1/subscription-plans/{plan_id}`

Request body (all optional): `name`, `description`, `status` (`draft`, `active`,
`paused`, `archived`).

The plan `amount`, `currency`, and `interval` cannot be changed after creation.
Create a new plan for a different price or interval.

### 7.6 Subscribers

Creating a subscriber also creates its first invoice and a checkout. The `201`
response contains the subscriber fields below plus `first_invoice` and
`checkout` (the same shapes as the invoice and checkout endpoints).

`POST /v1/subscribers/{subscriber_id}/remind` sends the latest pending invoice
reminder with a signed access link.

#### `POST /v1/subscribers`

Request body:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `plan_id` | UUID | Yes | Must be an active plan for the merchant |
| `email` | string | Yes | Valid email; unique per plan |
| `name` | string | No | Max 255 |

Response `201`:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Subscriber id |
| `plan_id` | UUID | Subscribed plan |
| `email` | string | Subscriber email |
| `name` | string or null | Subscriber name |
| `status` | string | `pending`, `active`, `renewal_due`, `past_due`, `paused`, or `cancelled` |
| `current_period_start` | ISO 8601 | Start of the current billing period |
| `current_period_end` | ISO 8601 | End of the current billing period |
| `access_ends_at` | ISO 8601 or null | When access ends: `current_period_end` plus `access_days` when the plan sets it (otherwise `null` while active); cancelling sets it to `current_period_end` |
| `next_billing_at` | ISO 8601 | When the next renewal invoice is due |
| `paused_at` | ISO 8601 or null | When the subscriber was paused |
| `cancelled_at` | ISO 8601 or null | When the subscriber was cancelled |
| `created_at` | ISO 8601 | When the subscriber was created |
| `first_invoice` | object | First invoice for the subscriber (create response only) |
| `checkout` | object | Integration checkout object for the first payment (create response only) |

Errors: `404` when the plan is not found; `409` when the plan is not active or
the email is already subscribed to that plan.

Example `data` in the `201` response (`checkout` abbreviated; it has the same
shape as the `POST /v1/checkouts` response):

```json
{
  "id": "4e5f6a7b-8c9d-4e0f-1a2b-3c4d5e6f7a8b",
  "plan_id": "5f6a7b8c-9d0e-4f1a-2b3c-4d5e6f7a8b9c",
  "email": "subscriber@example.com",
  "name": "Ada Example",
  "status": "pending",
  "current_period_start": "2026-11-30T12:00:00+00:00",
  "current_period_end": "2026-12-30T12:00:00+00:00",
  "access_ends_at": null,
  "next_billing_at": "2026-12-30T12:00:00+00:00",
  "paused_at": null,
  "cancelled_at": null,
  "created_at": "2026-11-30T12:00:00+00:00",
  "first_invoice": {
    "id": "3d4e5f6a-7b8c-4d9e-0f1a-2b3c4d5e6f7a",
    "subscriber_id": "4e5f6a7b-8c9d-4e0f-1a2b-3c4d5e6f7a8b",
    "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    "amount": "20.00",
    "currency": "NGN",
    "status": "pending",
    "period_start": "2026-11-30T12:00:00+00:00",
    "period_end": "2026-12-30T12:00:00+00:00",
    "due_at": "2026-11-30T13:00:00+00:00",
    "paid_at": null,
    "reminder_sent_at": null,
    "created_at": "2026-11-30T12:00:00+00:00"
  },
  "checkout": {
    "checkout_id": "6f1c2b7e-6d3a-4e8b-9a1f-2c3d4e5f6a7b",
    "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    "checkout_url": "https://checkout.example.com/pay/opaque-token",
    "state": "waiting",
    "payment_status": "pending",
    "amount": { "amount": "20.00", "currency": "NGN" },
    "expected_amount": "0.013333",
    "expires_at": "2026-11-30T13:00:00+00:00"
  }
}
```

#### `GET /v1/subscribers`

Query parameters: `subscriber_status`, `plan_id`, `search`, `page`, and `limit`
(default `20`, max `100`).

#### `GET /v1/subscribers/{subscriber_id}`

Returns the subscriber plus `invoices`: an array of invoice objects (see
[Subscription invoices](#77-subscription-invoices)).

#### `PATCH /v1/subscribers/{subscriber_id}`

Request body:

```json
{ "status": "paused" }
```

Supported values: `paused`, `active`, `cancelled`. A cancelled subscriber
returns `409` if you try to pause or reactivate it; cancellation is final. Other
statuses return `400`.

- `paused`: stops renewals; `paused_at` is set.
- `active`: sets the subscriber active; `paused_at` is cleared and
  `next_billing_at` moves to now if it was in the past.
- `cancelled`: sets `cancelled_at` and `access_ends_at = current_period_end`.
  Access ends at the end of the current paid period; extra `access_days` are not
  added on cancellation.

#### `POST /v1/subscribers/{subscriber_id}/remind`

Sends the latest pending invoice reminder. A reminder can be sent at most once
every 24 hours per invoice; a repeat within 24 hours of the last reminder
returns `409`. Returns `409` when there is no pending invoice.

### 7.7 Subscription invoices

#### `GET /v1/subscription-invoices`

Query parameters: `invoice_status` (`pending`, `paid`, `failed`, `expired`,
`void`), `subscriber_id`, `page`, and `limit` (default `20`, max `100`).

#### `GET /v1/subscription-invoices/{invoice_id}`

Returns:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Invoice id |
| `subscriber_id` | UUID | Subscriber id |
| `transaction_id` | UUID or null | Payment transaction for the invoice checkout |
| `amount` | string | Invoice amount, fiat major units |
| `currency` | string | Fiat currency |
| `status` | string | `pending`, `paid`, `failed`, `expired`, or `void` |
| `period_start` | ISO 8601 | Billing period start |
| `period_end` | ISO 8601 | Billing period end |
| `due_at` | ISO 8601 | Payment due time |
| `paid_at` | ISO 8601 or null | When the invoice was paid |
| `reminder_sent_at` | ISO 8601 or null | When the last reminder was sent |
| `created_at` | ISO 8601 | When the invoice was created |

Example `data` in the `200` response:

```json
{
  "id": "3d4e5f6a-7b8c-4d9e-0f1a-2b3c4d5e6f7a",
  "subscriber_id": "4e5f6a7b-8c9d-4e0f-1a2b-3c4d5e6f7a8b",
  "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "amount": "20.00",
  "currency": "NGN",
  "status": "pending",
  "period_start": "2026-11-30T12:00:00+00:00",
  "period_end": "2026-12-30T12:00:00+00:00",
  "due_at": "2026-11-30T13:00:00+00:00",
  "paid_at": null,
  "reminder_sent_at": null,
  "created_at": "2026-11-30T12:00:00+00:00"
}
```

#### `POST /v1/subscription-invoices/{invoice_id}/checkout`

Creates or reuses a payable checkout for a pending invoice. If the invoice
already has a live checkout, that checkout is returned with `201` instead of
creating a second one; if its attempt has expired or is underpaid, a new attempt
is created. Returns `201` with the same checkout payload as
`POST /v1/checkouts`. The invoice's `transaction_id` links to the transaction
created for its checkout.

If the invoice has `expired` and its subscriber is `past_due`, calling this
endpoint recovers the subscription: a fresh pending invoice for a new billing
period is created (the subscriber becomes `renewal_due` and a
`subscription.renewal_due` event is sent), and its checkout is returned with
`201`. Paying it reactivates the subscriber. This creates a new billing period;
it does not charge the missed period. The expired invoice remains expired.
Contact LDB support if the missed period needs to be collected separately.

Errors: `409` when the invoice is not pending (other than the `past_due`
recovery case above); `502`/`503` when checkout creation cannot complete.

### 7.8 Account

#### `GET /v1/account`

Returns the merchant, environment, and key id for the authenticated request.
Use it to confirm request signing works or to check which account and
environment a key belongs to. It has no side effects.

Response `200`:

| Field | Type | Meaning |
| --- | --- | --- |
| `merchant_id` | UUID | Merchant id |
| `merchant_name` | string | Merchant display name |
| `environment` | string | `Sandbox` or `Production` |
| `key_id` | string | Key id used to sign the request |

Example `data` in the `200` response:

```json
{
  "merchant_id": "9d0e1f2a-3b4c-4d5e-6f7a-8b9c0d1e2f3a",
  "merchant_name": "Example Merchant",
  "environment": "Sandbox",
  "key_id": "0123456789abcdef"
}
```

## 8. Webhooks

Webhooks keep your backend in sync without polling. LDB sends an HTTP `POST` to
your configured endpoint when a payment, refund, settlement, or subscription
event occurs.

### 8.1 Setup

1. In the merchant dashboard, open **Settings → Webhooks**.
2. Set a separate URL for Sandbox and Production.
3. LDB generates a `whsec_...` signing secret the first time a URL is saved.
4. Reveal the secret in Production with MFA.
5. Use the test action to send a `webhook.test` event.
6. Inspect delivery history and replay failed events from the dashboard.

Rules:

- The endpoint must be a public URL. Production requires HTTPS; Sandbox accepts
  HTTP(S). Private, local, and link-local addresses are rejected.
- The webhook secret is separate from the API key. Never use the API key to
  verify webhooks.
- The secret is retained when you change the URL. There is no self-service
  rotation endpoint; contact LDB operations to rotate it.
- Production URL changes, secret reveals, test sends, and manual retries require
  MFA.

### 8.2 Signature

Headers:

```http
X-LDB-Webhook-Id: <event id, stable across retries>
X-LDB-Webhook-Timestamp: <unix seconds>
X-LDB-Webhook-Signature: v1=<hex HMAC-SHA256>
```

The `X-LDB-Webhook-Id` header matches the payload `id`. It is the same on every
attempt for an event, so it is the key to deduplicate on.

Signature input:

```text
<timestamp>.<raw request body>
```

Verification rules:

1. Reject timestamps more than 300 seconds from the current time.
2. Compute HMAC-SHA256 with the webhook secret as the UTF-8 key.
3. Compare the hex digest in constant time.
4. Deduplicate events using `X-LDB-Webhook-Id` (or the payload `id`; they match).
5. Verify before parsing and re-serializing the JSON. Sign the exact raw bytes
   received.

Keep the exact raw request body bytes for verification. Do not parse and
re-serialize the JSON before checking the signature.

Python:

```python
import hashlib
import hmac

message = f"{timestamp}.".encode() + raw_body
expected = "v1=" + hmac.new(
    webhook_secret.encode("utf-8"),
    message,
    hashlib.sha256,
).hexdigest()
valid = hmac.compare_digest(expected, signature_header)
```

Node.js:

```js
import { createHmac, timingSafeEqual } from "node:crypto";

const now = Math.floor(Date.now() / 1000);
const sent = Number(timestamp);
if (!Number.isFinite(sent) || Math.abs(now - sent) > 300) {
  throw new Error("Stale webhook timestamp");
}

const message = Buffer.concat([
  Buffer.from(`${timestamp}.`),
  rawBody, // exact raw request body bytes, before JSON.parse
]);
const expected =
  "v1=" + createHmac("sha256", webhookSecret).update(message).digest("hex");

if (
  Buffer.byteLength(expected) !== Buffer.byteLength(signatureHeader) ||
  !timingSafeEqual(Buffer.from(expected), Buffer.from(signatureHeader))
) {
  throw new Error("Invalid webhook signature");
}
```

### 8.3 Delivery and retries

| Condition | Behaviour |
| --- | --- |
| Timeout | 10 seconds |
| `2xx` | Delivered |
| `408`, `425`, `429`, `5xx`, transport error | Retried |
| Other `4xx` | Exhausted immediately |
| Backoff | `2^attempts` minutes after each failed attempt |
| Maximum attempts | 8 |
| Retry window | About 4 hours 15 minutes across all attempts |
| Ordering | Not guaranteed |

Return a `2xx` quickly and process the event asynchronously. A slow endpoint can
cause a timeout and a duplicate retry.

Each retry uses the same event `id` and payload (and the same
`X-LDB-Webhook-Id`), and is signed again with a fresh
`X-LDB-Webhook-Timestamp` and signature. Backoff waits after failed attempts are
2, 4, 8, 16, 32, 64, and 128 minutes, so up to 8 attempts are made in roughly
4 hours 15 minutes. Verify the timestamp on every attempt and deduplicate by
`X-LDB-Webhook-Id` (or payload `id`).

### 8.4 Event catalogue

| Event | When it is sent | Data fields |
| --- | --- | --- |
| `payment.paid` | Amount owed is fully covered | transaction fields |
| `payment.underpaid` | Payment is short | transaction fields |
| `payment.under_review` | Wrong asset or late payment is held for review | transaction fields |
| `payment.expired` | Session expires before payment | transaction fields |
| `payment.failed` | Reviewed payment is rejected | transaction fields |
| `refund.updated` | Refund completes | refund fields |
| `settlement.paid` | Merchant payout completes | settlement fields |
| `subscription.renewal_due` | Renewal invoice is created | invoice fields |
| `subscription.payment_failed` | Invoice becomes overdue | invoice fields |
| `webhook.test` | Manual test from the dashboard | test fields |

### 8.5 Common envelope

All events use the same outer shape:

```json
{
  "id": "evt_...",
  "type": "payment.paid",
  "timestamp": "2026-11-30T12:00:00+00:00",
  "data": {}
}
```

`id` is unique per event. Use it for deduplication. `timestamp` is ISO 8601.

### 8.6 Payment events

Applies to `payment.paid`, `payment.underpaid`, `payment.under_review`,
`payment.expired`, and `payment.failed`.

Data fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `transaction_id` | UUID | Transaction id |
| `reference` | string | LDB transaction reference |
| `external_reference` | string or null | Your reference |
| `checkout_id` | UUID or null | Latest payment attempt (checkout) id |
| `status` | string | Payment status |
| `amount` | string | Fiat major units |
| `currency` | string | Fiat currency |
| `fee_total` | string | Fee in major units |
| `vat_amount` | string | VAT in major units |
| `net_amount` | string | Net amount in major units |
| `received_amount` | string or null | Tokens received so far, token units |
| `remaining_amount` | string or null | Tokens still required, token units |
| `asset` | object or null | Expected checkout asset: `symbol`, `network`, `chain_id` |
| `environment` | string | `Sandbox` or `Production` |

`fee_total` excludes VAT. `net_amount = amount - fee_total - vat_amount`.

Example `payment.paid`:

```json
{
  "id": "evt_9f1c2b7e6d3a4e8b9a1f2c3d4e5f6a7b",
  "type": "payment.paid",
  "timestamp": "2026-11-30T12:00:00+00:00",
  "data": {
    "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    "reference": "TRAP2026K7Q2MZ",
    "external_reference": "order-123",
    "checkout_id": "6f1c2b7e-6d3a-4e8b-9a1f-2c3d4e5f6a7b",
    "status": "paid",
    "amount": "100.00",
    "currency": "NGN",
    "fee_total": "3.30",
    "vat_amount": "0.25",
    "net_amount": "96.45",
    "received_amount": "0.066667",
    "remaining_amount": "0.000000",
    "asset": {
      "symbol": "USDC",
      "network": "Base Sepolia",
      "chain_id": 84532
    },
    "environment": "Sandbox"
  }
}
```

The same shape is used for the other payment statuses; only `type` and
`data.status` change. `data.status` is `paid`, `underpaid`, `under_review`,
`expired`, or `failed`. No events are sent for `cancelled`.

`payment.under_review` currently carries the standard transaction fields above.
`asset` is the checkout's expected asset and network, not the observed asset
from the receipt. Fetch the transaction detail or contact the merchant
dashboard for the receipt context.

### 8.7 Refund event

`refund.updated`:

| Field | Type | Meaning |
| --- | --- | --- |
| `refund_id` | UUID | Refund id |
| `reference` | string | LDB refund reference |
| `transaction_id` | UUID | Parent transaction |
| `status` | string | Refund status |
| `reason` | string | Refund reason |
| `amount` | string | Fiat major units |
| `currency` | string | Fiat currency |
| `environment` | string | Environment |

```json
{
  "id": "evt_rfd_7c1c2b7e6d3a4e8b9a1f2c3d4e5f6a7b",
  "type": "refund.updated",
  "timestamp": "2026-11-30T12:05:00+00:00",
  "data": {
    "refund_id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "reference": "RF2026K7Q2MZ",
    "transaction_id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    "status": "completed",
    "reason": "overpayment",
    "amount": "5.00",
    "currency": "NGN",
    "environment": "Sandbox"
  }
}
```

This event is currently emitted when a refund reaches `completed`. Other refund
transitions can be read with `GET /v1/refunds/{refund_id}` or the merchant
dashboard.

### 8.8 Settlement event

`settlement.paid`:

| Field | Type | Meaning |
| --- | --- | --- |
| `settlement_id` | UUID | Settlement id |
| `reference` | string | LDB settlement reference |
| `status` | string | Settlement status |
| `currency` | string | Fiat currency |
| `gross_amount` | string | Gross amount |
| `fee_total` | string | Fee |
| `vat_amount` | string | VAT |
| `net_amount` | string | Net paid to the merchant |
| `environment` | string | Environment |

```json
{
  "id": "evt_stl_paid_2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f",
  "type": "settlement.paid",
  "timestamp": "2026-11-30T12:10:00+00:00",
  "data": {
    "settlement_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
    "reference": "ST2026K7Q2MZ",
    "status": "paid",
    "currency": "NGN",
    "gross_amount": "100.00",
    "fee_total": "3.30",
    "vat_amount": "0.25",
    "net_amount": "96.45",
    "environment": "Sandbox"
  }
}
```

The Integration API does not provide a settlement endpoint; use the merchant
dashboard for settlement details.

### 8.9 Subscription events

Applies to `subscription.renewal_due` and `subscription.payment_failed`.

| Field | Type | Meaning |
| --- | --- | --- |
| `invoice_id` | UUID | Invoice id |
| `subscriber_id` | UUID | Subscriber id |
| `plan_id` | UUID | Plan id |
| `amount` | string | Fiat major units |
| `currency` | string | Fiat currency |
| `status` | string | Invoice status |
| `period_start` | ISO 8601 | Billing period start |
| `period_end` | ISO 8601 | Billing period end |
| `due_at` | ISO 8601 | Payment due time |
| `environment` | string | Environment |

```json
{
  "id": "evt_3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a",
  "type": "subscription.renewal_due",
  "timestamp": "2026-11-30T12:15:00+00:00",
  "data": {
    "invoice_id": "3d4e5f6a-7b8c-4d9e-0f1a-2b3c4d5e6f7a",
    "subscriber_id": "4e5f6a7b-8c9d-4e0f-1a2b-3c4d5e6f7a8b",
    "plan_id": "5f6a7b8c-9d0e-4f1a-2b3c-4d5e6f7a8b9c",
    "amount": "20.00",
    "currency": "NGN",
    "status": "pending",
    "period_start": "2026-11-30T12:15:00+00:00",
    "period_end": "2026-12-30T12:15:00+00:00",
    "due_at": "2026-11-30T13:15:00+00:00",
    "environment": "Sandbox"
  }
}
```

`subscription.payment_failed` uses the same shape; `data.status` is `expired`.

The invoice's `transaction_id` links the renewal invoice to its payment
transaction; match it with `data.transaction_id` in payment webhooks.

### 8.10 Test event

`webhook.test`:

```json
{
  "id": "evt_5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b",
  "type": "webhook.test",
  "timestamp": "2026-11-30T12:20:00+00:00",
  "data": {
    "message": "This is a test event from LDB.",
    "environment": "Sandbox"
  }
}
```

### 8.11 Webhook best practices

- Verify the signature before parsing the event as trusted data.
- Deduplicate by `X-LDB-Webhook-Id` (or payload `id`); retries and lease
  recovery can deliver the same event again.
- Return `2xx` quickly; enqueue work and process asynchronously.
- Do not rely on event order. Fetch the resource if order matters.
- Log the event id, type, and timestamp for support.
- Use HTTPS and a stable public endpoint.
- Treat webhook events as notifications, not as the only source of truth. The
  transaction, refund, and invoice endpoints remain authoritative.

## 9. Status reference

### 9.1 Payment statuses

| Status | Meaning |
| --- | --- |
| `pending` | Waiting for payment |
| `underpaid` | Confirmed funds are below the expected amount |
| `paid` | Confirmed funds equal the expected amount |
| `overpaid` | Confirmed funds exceed the expected amount; `payment.paid` still reports `status: paid` |
| `under_review` | Funds are held for manual review |
| `expired` | Payment window expired |
| `failed` | Terminal failure |
| `cancelled` | Cancelled |

### 9.2 Checkout states

`waiting`, `success`, `partial`, `under_review`, `session_expired`, `failed`.

### 9.3 Refund statuses

`processing`, `completed`, `rejected`.

### 9.4 Settlement statuses

Transaction `settlement_status`: `unsettled`, `batched`, `settled`, `refunded`,
`held`.

`settlement.paid` webhook `data.status`: `paid`.

### 9.5 Subscription statuses

Plan: `draft`, `active`, `paused`, `archived`.

Subscriber: `pending`, `active`, `renewal_due`, `past_due`, `paused`,
`cancelled`.

Invoice: `pending`, `paid`, `failed`, `expired`, `void`.

When a renewal invoice is created the subscriber becomes `renewal_due`. If the
invoice is not paid by `due_at`, the invoice becomes `expired`, the subscriber
becomes `past_due`, and `subscription.payment_failed` is sent with
`data.status = "expired"`. No further renewal invoices are created while the
subscriber is `past_due`. To recover a `past_due` subscriber, call
`POST /v1/subscription-invoices/{invoice_id}/checkout` with the expired invoice
(see [Subscription invoices](#77-subscription-invoices)).

## 10. HTTP errors

| HTTP | Meaning | Retry? |
| --- | --- | --- |
| `400` | Bad request, missing required header, or a business rule was broken | No; fix the request |
| `401` | Missing/invalid auth, bad signature, stale timestamp | No; fix the signature |
| `403` | Suspended merchant or ineligible environment | No; resolve account state |
| `404` | Resource not found for this merchant/environment | No |
| `409` | Idempotency conflict, nonce replay, invalid state transition, a request with the same idempotency key still in progress, or a duplicate `external_reference` with a different amount or currency | Transient in-progress conflict: wait and retry with the same key. Otherwise no; resolve the conflict |
| `422` | Request validation failure; `errors` lists each failing field and reason | No; fix the payload |
| `429` | Rate limit exceeded; `Retry-After` gives the seconds to wait | Yes; wait `Retry-After` seconds then back off |
| `502` | Upstream allocation/provider failure | Yes; retry with backoff |
| `503` | Temporary dependency failure | Yes; retry with backoff |
| `500` | Unexpected server error | Yes; retry with backoff using the same `Idempotency-Key`, and contact support if it persists |

## 11. Sandbox testing and go-live checklist

### Sandbox

- Use a `ldb_test_` key with the Sandbox base URL.
- Sandbox payments are real Base Sepolia testnet transfers; there is no
  simulation endpoint.
- Fund testnet wallets from a Base Sepolia faucet before testing.
- Test successful payment, underpayment, overpayment, expiry, and webhook
  signature verification.
- Test idempotent checkout and refund retries.
- Test a stale timestamp and a reused nonce to confirm your error handling.
- Test webhook retries with a deliberately failing endpoint in a staging
  environment.

### Go-live

- Merchant KYB is verified at Band B or C.
- Production API key is created and stored in your secret manager.
- Production webhook URL is set over HTTPS and its secret is stored securely.
- Webhook signature verification and deduplication are deployed.
- Idempotency keys are generated from stable business identifiers.
- Rate-limit and retry handling is implemented.
- Monitoring/alerting covers `401`, `403`, `409`, `429`, `5xx`, and webhook
  delivery failures.
- A key-rotation runbook exists, because rotation revokes the previous key
  immediately.

## 12. Security checklist

- Keep API keys server-side only.
- Store keys and webhook secrets in a secret manager, not in source control.
- Use separate keys and secrets for Sandbox and Production.
- Verify every webhook signature before acting on the event.
- Deduplicate webhooks by event `id`.
- Use HTTPS everywhere.
- Do not log full API keys, webhook secrets, or sensitive customer data.
- Rotate keys immediately if exposed.
- Use the smallest number of systems that can access the key.
- Do not trust `external_reference` values from untrusted clients without
  validation.

## 13. Support and versioning

- API version: `v1`.
- Base URLs in this draft are placeholders; replace them with the final hosts
  before publishing.
- There is no self-service webhook-secret rotation; contact LDB operations.
- The API is versioned in the path (`/v1`). Additive changes (new optional
  fields, or new webhook fields or events) can be introduced without changing
  the version; breaking changes get a new version with an announced sunset
  period.
- Deprecations are announced in the changelog below and by your LDB integration
  contact.
- Changelog:
  - **2026-12-23:** `payment.paid` payload `data.status` is now always `paid`,
    including when confirmed funds exceed the expected amount.
  - **2026-12-22:** `payment.paid` is the single fulfilment event for both
    `paid` and `overpaid` transactions; `payment.overpaid` is no longer sent.
    Clarified post-expiry underpayments, held/rejected payments, duplicate
    references, subscription recovery and refund limits.
  - **2026-11-30 — v1:** initial release.

### Pre-publish checklist

Before publishing, replace every placeholder below and remove this checklist:

- [ ] Sandbox and Production base URLs in the intro table, code samples, and
  above (currently `*.example.com`).
- [ ] Hosted checkout host in the checkout example (`checkout.example.com`).
- [ ] Networks for USDC and USDT per environment in §1.
- [ ] Webhook sending IP allowlist, if LDB publishes fixed egress addresses
  (see §8.1).
- [ ] `Last updated` date and changelog entry for the publish date.

## Appendix A: signing test vector

This vector is for offline verification only. The sample key and timestamp are
not valid for live requests.

| Item | Value |
| --- | --- |
| Full API key | `ldb_test_0123456789abcdef_example-secret-value` |
| `X-LDB-Key-Id` | `0123456789abcdef` |
| Method | `POST` |
| Path | `/v1/checkouts` |
| Query | empty |
| Timestamp | `1796040000` |
| Nonce | `nonce-1` |
| Body | `{"amount":10000,"currency":"NGN","external_reference":"order-123"}` |

Canonical message:

```text
POST
/v1/checkouts

1796040000
nonce-1
{"amount":10000,"currency":"NGN","external_reference":"order-123"}
```

Expected signature:

```text
v1=30fb7ba225cfc8d8db33f45db9e7ca198deaf59445c543caec87c377fa4788be
```

Python verification:

```python
import hashlib
import hmac

key = "ldb_test_0123456789abcdef_example-secret-value"
body = b'{"amount":10000,"currency":"NGN","external_reference":"order-123"}'
timestamp = "1796040000"
nonce = "nonce-1"

message = f"POST\n/v1/checkouts\n\n{timestamp}\n{nonce}\n".encode() + body
signature = "v1=" + hmac.new(
    key.encode("utf-8"),
    message,
    hashlib.sha256,
).hexdigest()
print(signature)
# v1=30fb7ba225cfc8d8db33f45db9e7ca198deaf59445c543caec87c377fa4788be
```

### GET request with a query string

| Item | Value |
| --- | --- |
| Full API key | `ldb_test_0123456789abcdef_example-secret-value` |
| Method | `GET` |
| Path | `/v1/transactions` |
| Query | `limit=20&page=1` |
| Timestamp | `1796040000` |
| Nonce | `nonce-1` |
| Body | empty |

Canonical message:

```text
GET
/v1/transactions
limit=20&page=1
1796040000
nonce-1
```

Expected signature:

```text
v1=eac56f0969bf90394ed58dcf8d0134d572b6c3775bb54137debc8fbdb3437fbd
```

## Appendix B: webhook signing test vector

Offline verification only.

| Item | Value |
| --- | --- |
| Webhook secret | `whsec_example-secret-value` |
| Timestamp | `1796040000` |
| Body | see below |

Body:

```json
{"id":"evt_example","type":"webhook.test","timestamp":"2026-11-30T12:00:00+00:00","data":{"message":"This is a test event from LDB.","environment":"Sandbox"}}
```

Expected signature:

```text
v1=bf0a996e41551e8694e2615e61d253288c90f5451a3b7c4fcb91096453cc9da9
```

Python verification:

```python
import hashlib
import hmac

secret = "whsec_example-secret-value"
timestamp = "1796040000"
raw_body = b'{"id":"evt_example","type":"webhook.test","timestamp":"2026-11-30T12:00:00+00:00","data":{"message":"This is a test event from LDB.","environment":"Sandbox"}}'

message = f"{timestamp}.".encode() + raw_body
signature = "v1=" + hmac.new(
    secret.encode("utf-8"),
    message,
    hashlib.sha256,
).hexdigest()
print(signature)
# v1=bf0a996e41551e8694e2615e61d253288c90f5451a3b7c4fcb91096453cc9da9
```
