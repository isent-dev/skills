---
name: isent-cli
description: "Use the official isent CLI (isent-cli) to log in via browser device flow, verify domains, send emails, tail logs, and forward webhooks to localhost."
license: MIT
metadata:
  author: isent-dev
  version: "1.0.0"
---

# isent CLI Workflows

Use this skill when installing or running the `isent` command-line tool locally or in CI.

## Install
- npm: `npm install -g isent-cli`
- Homebrew: `brew install isent-dev/tap/isent`

## Common workflows
- Interactive login: `isent login --web`
- Verify a domain: `isent domains add mail.example.com` then `isent domains verify <id>`
- Send from terminal: `isent send --from hi@mail.example.com --to you@example.com --subject Hello --text Hi`
- Forward webhooks locally: `isent webhooks listen --forward-to http://localhost:3000/webhooks`
- CI diagnostics (with `ISENT_API_KEY` injected from CI secrets, never inline on the command line): `isent doctor --json`

Full CLI docs: https://docs.isent.dev/tools/cli
