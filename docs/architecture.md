# Architecture

## Picture

One human. One unified rulebook. Several bots with clear jobs. Work runs in
isolated threads under an organize-and-deliver layer.

```
                User
                  |
          Unified rulebook
         /        |        \
      Dot     Grok Bot    T3 Code
  goals &     drive &     execute &
  decisions   supervise   verify
         \        |        /
          rules & status sync
          proactive wake-up
                  |
              Orca Bot
           organize & deliver
                  |
            Ops circle
     platform · environments · resources
           /                \
  Company environment   Project environments
  (platform, build,     (product lines,
   services, knowledge)  validation)
                  |
            Orca Thread
               execute
```

See `assets/architecture-v4.png` and `assets/architecture-v5.png` for the
English renders used in public write-ups.

## Roles

| Role | Job |
|---|---|
| **User** | Asks in plain language. Approves irreversible steps. |
| **Unified rulebook** | Shared norms every bot follows (dispatch, acceptance, secrets, titles, stall handling). |
| **Dot** | Goals and decisions. Talks with the user. Stays in sync with Grok Bot. |
| **Grok Bot** | Drives and supervises. Proactively wakes Dot when work lands. Short evidence-backed reports. |
| **T3 Code** | Executes and verifies coding / research threads. Independent acceptance. |
| **Orca Bot** | Organizes and delivers. Picks environment via the ops circle. |
| **Ops circle** | Owns platform, environments, and resources. |
| **Orca Thread** | Does the actual work in an isolated worktree / branch. |

## Request flow (happy path)

1. User messages Dot (or Grok Bot).
2. Dot sets the goal; Grok Bot drives.
3. Orca Bot opens a thread in the right environment (prefer an existing named workspace).
4. The thread works in isolation; workers follow a lightweight brief.
5. T3 Code (or the same orchestrator chain) verifies independently.
6. A completion event wakes Grok Bot → Grok Bot wakes Dot → user gets a short report with an evidence path.

## What stays private

Company names, host IDs, project codenames, issue content, live role tables,
secrets, and unsanitized logs never belong in a public fork of this design.
