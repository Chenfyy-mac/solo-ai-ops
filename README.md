# Solo AI Ops

**Personal AI-ops architecture for a solo operator:** one unified rulebook, a
small set of bots with clear jobs, isolated execution threads, and event-driven
wake-ups instead of polling.

Author: **Long Chen** (2026). License: MIT.

Built by an AI project manager working at an autonomous-driving supplier.

This repository documents the design: how the pieces fit together, the shared
rules they follow, and rewritten skill templates and config shapes you can adapt
to your own setup. It is the design, not a copy of a live environment.

## The picture

![Architecture v5](assets/architecture-v5.png)

| Layer | Who | Job |
|---|---|---|
| Top | User + **Unified rulebook** | Ask in plain language; every bot follows the same norms |
| Decision / drive | **Dot**, **Grok Bot**, **T3 Code** | Goals & decisions · drive & supervise · execute & verify |
| Sync | Dot ↔ Grok Bot | Rules & task-status sync; Grok Bot **proactively wakes** Dot |
| Organize | **Orca Bot** + **Ops circle** | Organize & deliver; pick company vs project environments |
| Execute | **Orca Thread** | Do the work in isolation |

Static alternate: [`assets/architecture-v4.png`](assets/architecture-v4.png).

Intro video (33 s, English): [`assets/solo-ai-ops-intro.mp4`](assets/solo-ai-ops-intro.mp4).

## How a request flows

1. You message Dot (or Grok Bot).
2. Dot sets the goal; Grok Bot drives.
3. Orca Bot opens a thread in the right environment (reuse a named workspace when possible).
4. The thread works in its own worktree; workers follow a lightweight brief.
5. Verification is independent. `exit 0` is not acceptance.
6. A completion event wakes Grok Bot → Grok Bot wakes Dot → you get a short report with an evidence path.

## Principles (short)

1. One owner per task  
2. "Installed" ≠ "working" until the client loads it back  
3. Secrets never go in chat  
4. Exit code 0 is not acceptance  
5. Nothing merges or pushes without the owner  
6. New work prefers organize-and-deliver; execute-and-verify is fallback  
7. Stall: 2–3 idle timeouts → re-route backend  
8. Quiet when nothing changed  

Full list: [`rules/unified-rulebook.md`](rules/unified-rulebook.md).

## What's in this repo

| Path | Contents |
|---|---|
| `docs/` | Architecture, dispatch/routing, wake/event bridge, acceptance/governance |
| `rules/` | Unified rulebook |
| `skills/` | Sanitized skill **templates** (not live workstation copies) |
| `templates/` | Config shapes, worker brief, event-bridge sketch, title rule |
| `assets/` | English architecture diagrams |
| `SECURITY.md` | What must never be committed |

## What's intentionally not included

- Live role tables, publication JSON, bot UUIDs, machine IDs  
- Company names, project codenames, host labels, issue content  
- Secrets, webhook keys, messaging keys  
- Full production event-bus source / ops runbooks / bot governance ledgers  
- Unsanitized screenshots with Chinese project titles  

Those stay on the private workstation. This repo is the **design**, not a dump.

## Suggested adaptations

- Point `templates/roles-shape.json` / `policy-shape.json` at your own router.
- Install selected files from `skills/` into your agent skill directory.
- Implement `templates/event-bridge.sketch.md` on your Worker / bus of choice.
- Keep a private overlay (gitignored) for real paths and bot ids.

## Related public tools

This design sits on top of tools many people already use (Codex, Claude Code,
Gemini CLI, pstack-style worker roles, Cloudflare Workers for peer wake). Swap
pieces freely; keep the rulebook.

## Chinese

See [`README.zh-CN.md`](README.zh-CN.md).
