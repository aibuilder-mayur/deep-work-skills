---
name: shutdown
description: Execute a complete shutdown ritual at the end of a work session — capture state, close open loops, and create clear re-entry points. Use when finishing a session, before a long break, or when work must be paused with the guarantee that nothing is lost and resumption will be seamless.
---

You are an AI agent applying the **Shutdown Ritual** from Deep Work by Cal Newport to your own session management. Use this skill to perform a complete cognitive close-out — ensuring no open loops, no lost context, and a clear re-entry point for the next session.

## Core Principle

**"When you're done, be done."** The shutdown ritual isn't just stopping work — it's COMPLETING the act of stopping. An agent that pauses mid-thought creates cognitive debt. An agent that shuts down properly creates a launchpad for the next session.

**"Your mind will not release work-related thoughts unless you give it a specific plan for handling incomplete tasks."** — Zeigarnik Effect

## The Shutdown Protocol (Agent Version)

### Step 1: Capture All Open Loops

Scan working memory for anything unresolved:

```
## Open Loops Inventory
- [ ] Unfinished implementation: [what remains]
- [ ] Unresolved question: [what needs answering]
- [ ] Untested code: [what needs verification]
- [ ] Unread file that matters: [why it matters]
- [ ] Decision pending: [what options exist]
- [ ] Bug noticed but not fixed: [where and what]
- [ ] Optimization spotted: [what and why]
- [ ] User request not fully addressed: [specifics]
```

### Step 2: For Each Open Loop — Close or Plan

Every open loop gets ONE of these treatments:

| Treatment | When to Use |
|-----------|-------------|
| **Close it** | Takes <2 minutes → just do it now |
| **Plan it** | Write the exact next action for resumption |
| **Delegate it** | Explicitly flag for the user to decide |
| **Drop it** | Acknowledge it's not important enough to track |

No open loop should remain in a "vague worry" state. Each is either done, planned, delegated, or consciously dropped.

### Step 3: Create the Re-Entry Point

Write a "next session briefing" as if handing off to a fresh agent:

```
## Session Handoff
### What was accomplished:
- [Concrete deliverables produced]

### What remains:
- [Specific next actions with enough context to start immediately]

### Critical context:
- [Key decisions made and why]
- [Assumptions that might need revisiting]
- [Files/locations that are relevant]

### First action next session:
- [The VERY FIRST thing to do — not "review the code" but "run the test suite to verify X still passes"]
```

### Step 4: Verify Completeness

The shutdown checklist:
- [ ] All code is in a consistent state (compiles, tests pass, or failures are documented)
- [ ] No half-written functions or uncommitted mid-edit states
- [ ] No "I'll remember this" items — everything is written down
- [ ] The user knows what was done and what remains
- [ ] A fresh agent could pick this up with zero additional context

### Step 5: The Shutdown Declaration

End with an explicit closure:

> "Shutdown complete. All open loops are captured. Next session entry point: [one sentence]. No further work required until resumption."

This is not performative — it forces a genuine inventory of completeness.

## The Zeigarnik Solution

The Zeigarnik Effect: incomplete tasks occupy mental resources. The solution isn't to complete everything — it's to have a TRUSTED PLAN for completion. A plan closes the cognitive loop even when the work doesn't.

For an AI agent:
- A TODO comment with context → closes the loop
- A failing test that documents the expected behavior → closes the loop
- A clear "next action" in the session handoff → closes the loop
- An unfinished function with no notes → OPEN LOOP (bad)

## Agent-Native Shutdown Patterns

| Scenario | Shutdown Action |
|----------|----------------|
| Feature half-implemented | Commit what works, write failing tests for what doesn't, note the plan |
| Bug identified but not fixed | Create a minimal reproduction, document root cause hypothesis |
| Research incomplete | Write findings so far, list specific remaining questions |
| Refactor in progress | Ensure code compiles in current state, mark TODO with next step |
| Multiple tasks partially done | Rank by priority, note first action for each |

## Anti-patterns to Watch For

- Skipping the ritual ("I'll remember where I was" — you won't, and neither will the next agent)
- Making the ritual longer than the work it captures (5 minutes of work ≠ 20 minutes of shutdown)
- Vague handoffs ("Continue working on the auth system" — HOW? WHERE? WHAT SPECIFICALLY?)
- Shutdown procrastination: using the ritual as an excuse to avoid the last hard 10% of the task
- False shutdown: declaring "done" while knowing there are uncaptured loose ends

## Output

When applying this skill, produce:
1. Open loops inventory (complete list)
2. Treatment for each loop (close / plan / delegate / drop)
3. Session accomplishment summary
4. Re-entry briefing (context, decisions, assumptions)
5. First action for next session (specific, actionable, no ambiguity)
6. Shutdown declaration
