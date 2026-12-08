---
name: isent
description: "Send transactional or batch email, verify sending domains, manage templates, and handle webhooks with isent. Use when integrating email sending, domain DNS setup, or API calls to api.isent.dev."
license: MIT
metadata:
  author: isent-dev
  version: "1.0.0"
---

# isent Email Integration

Use this skill whenever a project sends email, verifies domains, manages contacts/templates, or integrates with the isent API.

## Golden rules
1. **Server-side only**: Read `ISENT_API_KEY` from server environment variables. Never commit secrets or bundle keys into client code.
2. **Least-privilege keys**: Use a `sending_access` key (optionally restricted to one domain) when an app only sends mail; reserve `full_access` for domain/webhook/contact management.
3. **Exact contract**: Always check https://isent.dev/docs/llms.txt or [references/api.md](references/api.md) instead of guessing payload fields.
4. **Idempotency**: Pass a stable `Idempotency-Key` header on `POST /v1/emails`, `POST /v1/emails/batch`, and `POST /v1/events` so retries never duplicate email.
5. **Safe retries**: For raw HTTP calls, retry only `GET` requests or `POST` requests carrying an `Idempotency-Key`, and only on `429` (`rate_limit_exceeded`, obeying `retry-after`) or `5xx` (except `501`) — never other `4xx` responses or `monthly_quota_exceeded`. Official isent SDKs already retry automatically; do not wrap SDK calls in an extra retry loop.

## Quick send (HTTP API)

Pass the bearer header via stdin (`--config -`) so `$ISENT_API_KEY` never appears in `ps` process arguments:

```bash
printf 'header = "Authorization: Bearer %s"\n' "$ISENT_API_KEY" | \
  curl --config - -sS -X POST https://api.isent.dev/v1/emails \
    -H "Content-Type: application/json" \
    -H "Idempotency-Key: order-12345" \
    -d '{"from":"receipts@mail.example.com","to":["user@example.com"],"subject":"Your receipt","text":"Thanks for your order."}'
```

## References (read on demand)
- API endpoints, retries, and SDK packages: [references/api.md](references/api.md)
- Outbound webhook signature verification: [references/webhooks.md](references/webhooks.md)
- Domain DNS verification & deliverability: [references/deliverability.md](references/deliverability.md)
