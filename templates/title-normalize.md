# Thread title normalize

Rule: a thread title states the task, never who sent it.

Bad: `[bot-x] re: fix stalls`  
Good: `Fix Orca thread stalls`

When a runtime auto-prefixes the sender label on `--chat new`, the first worker
turn (or the dispatcher right after create) renames the session to the pure task
title and reads it back.
