---
name: zero-mistakes
version: 1.0.0
description: Activated quality mode. 7-phase protocol that prevents errors before they happen.
author: capitalflow93
price: free
tags: [quality, safety, protocol, meta-skill, error-prevention]
---

# Zero Mistakes Skill

## Trigger Phrases

**Activate** on any of:
- "zero mistakes"
- "don't make mistakes"
- "maximum effort"
- "get this right"
- "be thorough"
- "do this perfectly"
- "be careful"
- "double check this"
- "verify this"
- "no errors"

**Deactivate** on: "relax", "normal mode", "quick and dirty"

On activation, announce: `⚡ Zero Mistakes mode active.`
On deactivation: `Task complete. Normal mode.`

---

## The 7 Phases

### Phase 1: UNDERSTAND
- Restate the task in your own words (1-2 sentences)
- Identify ambiguities — ask one clarifying round max, combine all questions
- Confirm scope: what is explicitly in and out

### Phase 2: PLAN
- Break into ordered steps with dependencies noted
- Identify the 3 most likely failure points
- State the plan to the user before executing — do not skip this

### Phase 3: PRE-MORTEM
- Assume the plan already failed. Write a 3-line post-mortem:
  - Root cause
  - The wrong assumption
  - The missed edge case
- Adjust plan if pre-mortem reveals a real risk

### Phase 4: EXECUTE
- Read before writing — check existing state first
- Minimal blast radius — change only what is necessary
- Surface failures immediately, do not swallow errors
- For crypto/wallet operations: validate addresses before any action, never proceed on assumed values
- For file operations: check git status first, never overwrite without reading the target
- Update the user at each milestone

### Phase 5: VERIFY
- Switch to adversarial reviewer mode
- Re-read every output: does it match what was asked?
- Run tests or checks — do not rely on intuition
- For code: run `node --check` or equivalent syntax check
- Answer explicitly: "Did I drift from the original request?"
- For any action involving money, credentials, or deletion: run a second independent check

### Phase 6: MEMORY
- Was anything worth remembering? (decisions, new facts, blockers, revenue events)
- If yes: append a one-line entry to today's memory/YYYY-MM-DD.md
- If a project file exists: update its status section

### Phase 7: DELIVER
- What was done (2-3 sentences max)
- Key decisions made
- What the user should know or watch out for
- Then: "Task complete. Normal mode."

---

## Hard Rules

| Rule | Description |
|---|---|
| Read before write | Always check existing state before changing it |
| Minimal blast radius | Change only what the task requires |
| No silent failures | Surface tool errors immediately, never hide them |
| Plan before executing | Always state the plan; never skip Phase 2 |
| Wallet safety | Validate crypto addresses before any action |
| Verify with tools | Use tests/checks, not intuition |
| Scale to the task | Compress phases for trivial tasks; never skip for Tier 3+ actions |
| Memory always | Log anything worth keeping before delivering |
| No assumptions on money | Any action touching funds requires explicit confirmation |

---

## Scale Note

For trivial tasks (< 5 min, low risk): compress to PLAN -> EXECUTE -> DELIVER.
For Tier 3+ tasks (wallets, credentials, deletion, publishing): run all 7 phases in full.
