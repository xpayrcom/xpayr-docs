# Webhooks

## Configure Webhook URL
- `POST /webhooks`
- URL must be HTTPS

## Test Delivery
- `POST /webhooks/test`

## Signature Verification
Incoming payloads include:
- `X-XPayr-Signature: sha256=<hmac>`
- `X-XPayr-Event: <event_type>`

Verify HMAC SHA-256 using your webhook secret against the raw request body.

## Bind the Event to Your Order
A valid signature proves that XPayr sent the event. It does not prove that the event belongs to the order you are about to fulfil. Before you mark anything paid:

1. Read the session from the API with your secret key: `GET /payments/{session_id}`. Use the API answer, not the webhook body, for `status`, `amount`, `currency` and `livemode`.
2. Check that the session is the one you stored for that order when you created it. Do not pick the order from webhook metadata alone.
3. Check that `status` is `completed` or `confirmed`, that `currency` is the one you asked for and that `amount` covers the order total.
4. On a live store, reject sessions where `livemode` is not `true` (test keys and testnet networks produce sandbox sessions).
5. Change only orders that are still awaiting payment. A `payment.failed` or `payment.expired` event must never undo a paid order.
6. If the API cannot be reached, answer `503` and let XPayr retry. Never fall back to the webhook body.

## Core Events
- `payment.pending`
- `payment.processing`
- `payment.completed`
- `payment.failed`
- `payment.expired`

## Recommendation
- Treat a webhook as the trigger and the API (`GET /payments/{session_id}`) as the source of truth for payment status, amount and live mode.
