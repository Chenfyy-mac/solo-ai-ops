# Acceptance and governance

## Acceptance

| Claim | Required proof |
|---|---|
| Config / skill / bot "available" | Client read-back (`bot list`, `tools/list`, skill list). File-on-disk alone → say "files landed; client not verified". |
| Thread "completed" | Final delivery + real command output. `exit 0` / runtime `completed` ≠ business pass. |
| Merge / land / promote | Explicit owner approval (or a narrowly documented auto-land exception with rollback). |
| Secret handling | Values never appear in chat, skills, ledgers, or git — only location, purpose, scope. |

Independent acceptance stays on the same lead chain. The outer bot does not open a competing top-level accept thread.

## Report skeleton (to the human)

- One `- [short name](thread link)` per work item.
- Expand progress / next step only when there is a delta.
- Never write the top three lines "progress / blockers / next", and never write "blockers: none".
- On land or reject: result, blast radius, meaning.
- Local deliverable → `Artifact: <absolute path>`.
- No internal ids (task ids, waiter PIDs, model CLI strings) in the human-visible report.

## Governance

- One owner per task.
- Installed ≠ working until the client loads it back.
- Secrets never in chat.
- Exit code 0 is not acceptance.
- Nothing merges or pushes without the owner.
- Do not kill / stop / start / clear locks on production-like hosts unless the order explicitly allows it — and even then, prefer read-only first.
- Cross-project config conflicts, shared-contract changes, and seat-grab risk get escalated; routine project status does not.

## Capability map (living)

Maintain with evidence only:

1. Objects and relations (projects, owners, repos, workspaces, machines).
2. Capability catalog (what each tool/CLI/MCP can read or change).
3. Process map (intake → accept → land).
4. Selection rules (heard-of vs configured vs measured-working).
