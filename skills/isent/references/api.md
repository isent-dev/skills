# isent HTTP API & SDK Reference

- Base URL: `https://api.isent.dev/v1`
- OpenAPI 3.1 contract: https://isent.dev/api/openapi/sdk.json
- Docs index for LLMs: https://docs.isent.dev/llms.txt
- Authentication: `Authorization: Bearer $ISENT_API_KEY`

## Core endpoints

| Endpoint | Purpose | Key scope |
| --- | --- | --- |
| `POST /emails` | Send one transactional email (supports `Idempotency-Key`, attachments, headers, tags, scheduling) | `sending_access` or `full_access` |
| `POST /emails/batch` | Send up to 100 emails in one request | `sending_access` or `full_access` |
| `GET /emails/{id}` | Retrieve delivery status and events | `full_access` |
| `POST /emails/{id}/cancel` | Cancel a scheduled email | `full_access` |
| `POST /sandbox/emails` | Preview a message and sample event without delivery | Test key without a domain restriction |
| `GET /received-emails` and `GET /received-emails/{id}` | List and read retained mail | Live `full_access` |
| `GET /received-emails/{id}/attachments/{attachment_id}` | Download binary content | Live `full_access` |
| `POST /domains` | Add a sending/receiving domain and get DNS records | `full_access` |
| `POST /domains/{id}/verify` | Trigger DNS verification | `full_access` |
| `POST /events` | Emit a custom automation trigger event | `full_access` |
| `GET /webhooks` / `POST /webhooks` | Manage outbound webhook endpoints | `full_access` |

For a single send, set an inline attachment’s `content_id` to a unique value such as `logo` and reference `cid:logo` in HTML. Omit the ID for regular files. Batch sends exclude attachments.

## Error handling & retries

- Every error response is JSON with `{ name, message }` plus a request ID header.
- Retry ONLY `GET` requests or `POST` requests that carry a stable `Idempotency-Key`.
- Retry ONLY on `429` (`rate_limit_exceeded`, honoring `retry-after`), `5xx` (except `501`), or transient network errors.
- Never retry `400`, `401`, `403`, `404`, `422`, or `429` with `monthly_quota_exceeded`.

## Official SDK packages

| Language | Install | Requires |
| --- | --- | --- |
| TypeScript | `npm install @isent/isent` | Node.js LTS, Bun, Deno, Cloudflare Workers and other edge runtimes |
| Python | `pip install isent` | Python 3.10+ |
| Go | `go get isent.dev/go` | Go 1.25+ |
| Java | `implementation("dev.isent:isent:1.0.0")` | Java 11+ (the Spring Boot 4 starter: Java 17+) |
| .NET | `dotnet add package Isent` | .NET 8+, or .NET Standard 2.0 (.NET Framework 4.6.2+) |
| Ruby | `gem install isent` | Ruby 3.2+ |
| PHP | `composer require isent/isent guzzlehttp/guzzle` | PHP 8.2+ and a PSR-18 HTTP client with PSR-17 factories, such as Guzzle |
| Rust | `cargo add isent` | Rust 1.85+ |
| Elixir | `{:isent, "~> 1.0"}` | Elixir 1.15+ on OTP 26 or 27 |
