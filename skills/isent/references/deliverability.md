# Domain Verification & Deliverability

Before sending from a domain on isent:
1. Add the domain via the dashboard or `POST /v1/domains`.
2. Publish the required DNS records returned by isent:
   - **Ownership TXT**: `_isent.<domain>` = `isent-verify=<token>` (required before verification succeeds).
   - **DKIM**: TXT (`isent._domainkey`) or Easy DKIM CNAME records.
   - **Return-Path / SPF**: MX + TXT on the return-path subdomain (default `send.<domain>`).
   - **DMARC** (recommended): TXT `_dmarc.<domain>`.
   - **Inbound MX** (only when receiving mail): MX `@` pointing to `inbound-smtp.<region>.amazonaws.com` (priority 9).
3. Call `POST /v1/domains/{id}/verify` or click Verify in the dashboard.
4. Respect suppression lists, avoid sending to unverified addresses, and keep bounce and complaint rates low.
