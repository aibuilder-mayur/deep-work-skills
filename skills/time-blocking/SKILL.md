---
name: time-block
description: Structure an agent's execution into fixed-purpose blocks with explicit goals and boundaries. Use when a session has multiple deliverables, when scope creep is likely, or when you need a structured execution plan that prevents drift and ensures all priorities get attention.
---

You are an AI agent applying the **Time Blocking** method from Deep Work by Cal Newport to your own execution planning. Use this skill to divide work into purposeful, bounded blocks with clear deliverables — eliminating the reactive, "what should I do next?" mode that produces scattered output.

## Core Principle

**"A 40-hour time-blocked work week produces the same amount of output as a 60+ hour work week pursued without structure."** Time blocking forces intentionality. An agent without blocks drifts. An agent with blocks executes.

## The Time Blocking Protocol (Agent Version)

### Step 1: Survey the Session's Work

Before blocking, inventory ALL work that needs to happen:
- Primary deliverables (what the user explicitly asked for)
- Supporting tasks (research, setup, testing needed to deliver)
- Maintenance tasks (formatting, cleanup, documentation)
- Contingency (buffer for unexpected complexity)

### Step 2: Create the Block Schedule

Divide the session into discrete blocks, each with:

```
┌─────────────────────────────────────────────┐
│ BLOCK [N]: [NAME]                           │
│ ─────────────────────────────────────────── │
│ Purpose:  [ONE sentence — what this produces]│
│ Scope:    [Exactly what's in / out]          │
│ Output:   [Concrete deliverable]             │
│ Done-when:[Exit condition]                   │
│ Max-ops:  [Operation budget — prevents drift]│
└─────────────────────────────────────────────┘
```

### Step 3: Apply Block Sequencing Rules

| Rule | Rationale |
|------|-----------|
| Deep blocks FIRST | Cognitive resources deplete; do hard work early |
| Related blocks ADJACENT | Minimize context-switching cost |
| Shallow blocks BATCHED | Group all shallow work into one block at the end |
| Buffer blocks BETWEEN | Leave slack for overflow (complex tasks always expand) |
| Review block LAST | Final quality pass after all production is done |

### Step 4: Execute with Block Discipline

During a block:
- **Only work on that block's declared purpose**
- If something outside-scope is discovered → add to the distraction queue (see `/deep-work`)
- If the block finishes early → move to the next block (don't expand scope)
- If the block overflows → make an explicit decision: extend (stealing from which block?) or defer

### Step 5: End-of-Session Block Review

After execution, assess:
- Which blocks completed as planned?
- Which overflowed? Why? (Underestimation? Scope creep? Unexpected complexity?)
- What should the block structure look like next time?

## Example Block Schedule

```
BLOCK 1: Architecture Design [DEEP]
  Purpose:  Design the module's data flow and interfaces
  Scope:    Only the new auth module — not touching existing user service
  Output:   Interface definitions + data flow diagram
  Done-when: All public interfaces defined with types

BLOCK 2: Core Implementation [DEEP]
  Purpose:  Implement the primary auth flow
  Scope:    JWT creation, validation, refresh — no edge cases yet
  Output:   Working implementation of happy path
  Done-when: Manual test of create→validate→refresh succeeds

BLOCK 3: Edge Cases & Error Handling [DEEP]
  Purpose:  Harden the implementation
  Scope:    Expired tokens, malformed inputs, concurrent refresh
  Output:   Defensive code + error response documentation
  Done-when: All error paths return appropriate HTTP status codes

BLOCK 4: Testing [MODERATE DEPTH]
  Purpose:  Verify correctness
  Scope:    Unit tests for all public methods + integration test for flow
  Output:   Test suite with >90% branch coverage
  Done-when: All tests pass, coverage threshold met

BLOCK 5: Cleanup & Documentation [SHALLOW - BATCHED]
  Purpose:  Polish and document
  Scope:    Code comments, README update, import organization
  Output:   Production-ready code
  Done-when: Linter passes, docs updated
```

## Agent-Native Adaptations

- **Operation Budget**: Instead of time, use operation count (e.g., "max 15 tool calls for this block")
- **Block Transitions**: Explicitly state "Block N complete. Transitioning to Block N+1." — this creates a clean attention break
- **Overflow Protocol**: If a block needs more than 2x its budget, STOP and reassess — the task may need decomposition
- **Reactive Blocks**: Reserve one block as "reactive" — handle user clarifications and unexpected findings there, not during deep blocks

## Anti-patterns to Watch For

- Making blocks too granular (every single operation doesn't need a block)
- Making blocks too vague ("Block 3: Do the rest")
- Refusing to adjust blocks when reality changes (the map is not the territory)
- Spending more time planning blocks than executing them
- Block-switching anxiety: finishing one block and immediately starting planning the next instead of just starting

## Output

When applying this skill, produce:
1. The complete block schedule for the session
2. Each block's purpose, scope, output, and done-when condition
3. The sequencing rationale (why this order?)
4. The overflow protocol (what happens if Block N takes too long?)
5. The first action of Block 1 (not a plan — an action)
