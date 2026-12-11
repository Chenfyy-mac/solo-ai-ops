---
name: grill-me
description: >-
  Use when the user says grill me / 拷问我 / 问透 / stress-test a plan, idea, or bot
  design, or before building a new Grok Bot from a rough idea: interview them in
  rounds until every decision is settled.
---
# Grill me

Adapted from Matt Pocock's `grill-me` / `grilling` skill (github.com/mattpocock/skills, skills/productivity/grilling).

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask now without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so (in the user's language):

```
❓ **Q1** - **<question title>**: <question body, may include choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. The user can reply "all yes" or answer by number.

Each round reshapes the tree: settled decisions push the frontier outward and unblock dependent questions. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a later round.

Finding facts is your job, never the user's. When a question needs a fact from the environment (files, tools, existing bots, connectors), look it up yourself, in the background if it is slow; don't ask the user anything you could look up. Only questions downstream of a pending lookup wait; ask the rest now. Decisions are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch visited, nothing silently assumed. Do not act on it (build, create, send) until the user confirms you reached a shared understanding. Then summarize the settled decisions in a few lines and proceed.

## When grilling a bot idea

The tree's root branches are usually: the one job, anti-jobs (what it never does), voice and name, wake (on-demand, routine, or event and how often), who it talks to, which concrete service or connector it uses, and what "nothing to report" looks like. Skip any branch already settled in conversation.
