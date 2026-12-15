# isent Agent Skills

Official AI coding agent skills for [isent](https://isent.dev) — transactional email, inbound webhooks, and hosted MCP.

## Install

```bash
npx skills add isent-dev/skills
```

Or install directly from `isent.dev` via well-known discovery:

```bash
npx skills add https://isent.dev
```

## Included skills

| Skill | Description |
| --- | --- |
| `isent` | Send transactional or batch email, verify sending domains, manage templates, and handle webhooks with isent. Use when integrating email sending, domain DNS setup, or API calls to api.isent.dev. |
| `isent-inbound` | Receive inbound emails on isent, verify signed email.received webhooks on raw request bodies, deduplicate deliveries, and thread replies with In-Reply-To and References headers. |
| `isent-mcp` | Connect Claude Code, Cursor, Codex, or any Streamable HTTP MCP client to the hosted isent MCP server at https://isent.dev/mcp with least-privilege tool scoping. |
| `isent-cli` | Use the official isent CLI (isent-cli) to log in via browser device flow, verify domains, send emails, tail logs, and forward webhooks to localhost. |

## Links

- Docs: https://docs.isent.dev
- Hosted MCP: https://isent.dev/mcp
- LLM docs index: https://docs.isent.dev/llms.txt

## License

MIT
