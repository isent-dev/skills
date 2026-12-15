---
name: isent-inbound
description: "Receive inbound emails on isent, verify signed email.received webhooks on raw request bodies, deduplicate deliveries, and thread replies with In-Reply-To and References headers."
license: MIT
metadata:
  author: isent-dev
  version: "1.0.0"
---

# isent Inbound Email & Signed Webhooks

Use this skill when setting up inbound email receiving, `email.received` webhook handlers, attachment handling, or reply threading.

## Workflow
1. Enable receiving on a verified domain and publish the inbound MX record (`inbound-smtp.<region>.amazonaws.com`, priority 9).
2. Create a webhook endpoint subscribed to `email.received` and store its `whsec_...` signing secret in a server-side environment variable.
3. In your webhook route:
   - Capture the **raw request body** before JSON parsing.
   - Verify `webhook-id`, `webhook-timestamp`, and `webhook-signature` (see [references/webhook-verification.md](references/webhook-verification.md)).
   - Persist `webhook-id` with a unique constraint so redeliveries are idempotent.
   - Return HTTP `200` promptly and perform heavy work asynchronously.
4. Deduplicate processing by `data.email_id`. With a live full-access key, fetch the retained message from `GET /v1/received-emails/{id}` using that ID. Download individual files with `GET /v1/received-emails/{id}/attachments/{attachment_id}`.
5. Use the original RFC Message-ID from `data.message_id` for threading when present. Keep the isent record ID separate.
6. When replying to an inbound message via `POST /v1/emails`, pass `headers: { "In-Reply-To": messageId, "References": referencesChain }` so email clients thread the conversation accurately.

Full docs: https://docs.isent.dev/sending/inbound and https://docs.isent.dev/security/webhooks
