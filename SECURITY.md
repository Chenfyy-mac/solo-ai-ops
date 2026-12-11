# Security

## What this repo is

Design docs, sanitized skill templates, and placeholder config shapes for a
personal AI-ops architecture (one human + several bots + one unified rulebook).

## What this repo is NOT

- Not a dump of a live production environment
- Not a place for API keys, webhook credentials, messaging keys, cookies, or tokens
- Not a place for company names, hostnames, IPs, project codenames, issue content,
  or other people's personal data

## Reporting

If you find a secret or company identifier that slipped into a commit or file,
open an issue (without pasting the secret) or email the maintainer privately.
Do not post secrets in public issues or PRs.

## Hard rules for forks / adapters

1. Secrets never go in chat, skills, tickets, or git.
2. "Installed" is not "working" until the client loads the config back.
3. Exit code 0 is not acceptance.
4. No merge / push without the owner.
5. Company-sensitive material stays on the authorized workstation; only sanitized
   generic design leaves that machine.
