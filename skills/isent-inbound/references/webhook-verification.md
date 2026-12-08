# Standard Webhooks Verification

isent signs every webhook delivery following the Standard Webhooks specification.

## Headers
- `webhook-id`: Unique event delivery ID (use for idempotent deduplication).
- `webhook-timestamp`: Unix timestamp in integer seconds (reject deliveries where `Math.abs(nowSeconds - timestamp) > 300`, covering both >5 minutes old and >5 minutes in the future).
- `webhook-signature`: Space-delimited list of `v1,<base64>` HMAC-SHA256 signatures.

## Verification algorithm
1. Read the **exact raw request body** bytes before any JSON parser runs.
2. Validate `webhook-id`, `webhook-timestamp` (strict integer seconds with `Math.abs(nowSeconds - timestamp) <= 300`), and `webhook-signature`; return HTTP `400` immediately if any header is missing or out of range.
3. Strip the `whsec_` prefix from your endpoint signing secret and base64-decode the key bytes.
4. Construct the signed payload string: `${webhookId}.${webhookTimestamp}.${rawBody}`.
5. Compute `HMAC-SHA256(keyBytes, signedPayload)` and base64-encode it.
6. Compare in constant time against every `v1,<sig>` entry in `webhook-signature`; return HTTP `400` before recording `webhook-id` or running side effects unless at least one signature matches.
7. After verification succeeds, record `webhook-id` with a unique constraint before running side effects and return HTTP 200 quickly.

## Subscribable event types

- `email.sent`
- `email.delivered`
- `email.delivery_delayed`
- `email.bounced`
- `email.complained`
- `email.opened`
- `email.clicked`
- `email.suppressed`
- `email.received`
- `email.scheduled`
- `email.failed`
- `domain.created`
- `domain.updated`
- `domain.deleted`
- `contact.created`
- `contact.updated`
- `contact.deleted`
