# isent HTTP API & SDK Reference

- Base URL: `https://api.isent.dev/v1`
- OpenAPI 3.1 contract: https://isent.dev/api/openapi/sdk.json
- Docs index for LLMs: https://isent.dev/docs/llms.txt
- Authentication: `Authorization: Bearer $ISENT_API_KEY`

## Core endpoints

| Endpoint | Purpose | Key scope |
| --- | --- | --- |
| `POST /emails` | Send one transactional email (supports `Idempotency-Key`, attachments, headers, tags, scheduling) | `sending_access` or `full_access` |
| `POST /emails/batch` | Send up to 100 emails in one request | `sending_access` or `full_access` |
| `GET /emails/{id}` | Retrieve delivery status and events | `full_access` |
| `POST /emails/{id}/cancel` | Cancel a scheduled email | `full_access` |
| `POST /domains` | Add a sending/receiving domain and get DNS records | `full_access` |
| `POST /domains/{id}/verify` | Trigger DNS verification | `full_access` |
| `POST /events` | Emit a custom automation trigger event | `full_access` |
| `GET /webhooks` / `POST /webhooks` | Manage outbound webhook endpoints | `full_access` |

## Error handling & retries

- Every error response is JSON with `{ name, message }` plus a request ID header.
- Retry ONLY `GET` requests or `POST` requests that carry a stable `Idempotency-Key`.
- Retry ONLY on `429` (`rate_limit_exceeded`, honoring `retry-after`), `5xx` (except `501`), or transient network errors.
- Never retry `400`, `401`, `403`, `404`, `422`, or `429` with `monthly_quota_exceeded`.

## SDK status

Official SDK packages are not published yet; call the REST API directly with each language's native HTTP client.
