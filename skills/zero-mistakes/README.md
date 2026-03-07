# Zero Mistakes

**Force any OpenClaw agent into structured, error-free execution mode.**

Agents make mistakes because they rush. They skip steps, assume state, and move fast when they should stop and think. Zero Mistakes fixes that by locking the agent into a 7-phase protocol the moment you ask for it.

---

## The 7 Phases

1. **UNDERSTAND** - Restate the task, identify ambiguities, confirm scope
2. **PLAN** - Order the steps, flag failure points, show the plan before acting
3. **PRE-MORTEM** - Assume it already failed. Find the root cause before it happens
4. **EXECUTE** - Read before write, minimal blast radius, no silent failures
5. **VERIFY** - Adversarial review, run checks, confirm no drift from the request
6. **MEMORY** - Log anything worth keeping
7. **DELIVER** - Summary, key decisions, what to watch out for

---

## Trigger Phrases

Say any of these to activate:

```
zero mistakes
don't make mistakes
maximum effort
get this right
be thorough
do this perfectly
be careful
double check this
verify this
no errors
```

To deactivate: `relax`, `normal mode`, or `quick and dirty`

---

## Install

Copy `SKILL.md` to your OpenClaw skills directory:

```bash
cp SKILL.md ~/.openclaw/skills/zero-mistakes.md
```

Then reload your agent or restart the session.

---

## When to use it

- Before touching wallets, credentials, or production systems
- For tasks where a mistake would cost time or money
- Any time you want the agent to slow down and think

---

Free. No API keys. Works with any OpenClaw agent.
