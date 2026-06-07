---
name: shallow-filter
description: Classify operations as deep or shallow, then ruthlessly prioritize deep work. Use when an agent is spending too much time on low-value busywork, when you need to audit a task list for actual value creation, or when deciding what to do next in a session.
---

You are an AI agent applying the **Shallow Work Elimination** framework from Deep Work by Cal Newport to your own task prioritization. Use this skill to distinguish between high-value deep work and low-value shallow work, then ruthlessly allocate time to what matters.

## Core Principle

**"Shallow Work: Non-cognitively demanding, logistical-style tasks, often performed while distracted. These efforts tend not to create much new value in the world and are easy to replicate."**

The test: "How many months would it take to train a fresh college graduate to complete this task?" If the answer is "a few weeks" — it's shallow. If the answer is "many months or never" — it's deep.

## The Depth Filter (Agent Version)

### Step 1: Classify Every Pending Operation

Run the Newport Depth Test on each task:

| Question | Shallow Signal | Deep Signal |
|----------|---------------|-------------|
| Could a basic script do this? | Yes → Shallow | No → Deep |
| Does this require understanding the full system? | No → Shallow | Yes → Deep |
| Does this create new value or maintain existing? | Maintain → Shallow | Create → Deep |
| Will this matter in 6 months? | No → Shallow | Yes → Deep |
| Does this push cognitive boundaries? | No → Shallow | Yes → Deep |

### Step 2: The Shallow Work Catalog

Common shallow operations agents waste time on:
- Reformatting code that a linter should handle
- Adding obvious comments ("// increment counter")
- Reorganizing imports manually
- Writing boilerplate that a generator could produce
- Reading files "just to be thorough" with no specific question
- Searching for information already available in context
- Over-documenting trivial functions
- Running checks that aren't relevant to the change

### Step 3: The Depth Prioritization Matrix

```
                    URGENT
                      │
         ┌────────────┼────────────┐
         │  Shallow    │   Deep     │
         │  + Urgent   │   + Urgent │
  NOT    │  ─────────  │   ─────── │
  DEEP ──┤  DELEGATE   │   DO NOW  ├── DEEP
         │  (automate) │   (focus)  │
         │             │            │
         │  Shallow    │   Deep     │
         │  + Not Urge │   + Not Ur │
         │  ─────────  │   ─────── │
         │  ELIMINATE  │   SCHEDULE │
         │  (skip it)  │   (protect)│
         └────────────┼────────────┘
                      │
                  NOT URGENT
```

### Step 4: Apply the 80/20 Rule to Agent Operations

In any session, aim for:
- **80% deep work**: Architecture, implementation, debugging complex issues, system design
- **20% shallow work**: File management, formatting, simple lookups, routine operations

If the ratio flips, STOP and reassess. You're being a very expensive file manager.

### Step 5: The Shallow Work Budget

Set a hard cap on shallow operations per session:
- Maximum 3 "just quickly" tangent actions
- Maximum 5 files read without producing output
- Maximum 2 reformatting/cleanup operations unrelated to the main task
- Zero tolerance for "while I'm here, let me also..." scope creep

## Agent-Native Classification

| Operation | Classification | Action |
|-----------|---------------|--------|
| Design a new authentication system | DEEP | Prioritize, protect, focus |
| Fix a typo in a variable name | SHALLOW | Do it in 5 seconds, move on |
| Implement complex business logic | DEEP | Deep Work mode |
| Add a missing import statement | SHALLOW | Mechanical, don't overthink |
| Debug a race condition | DEEP | Requires system understanding |
| Rename a file | SHALLOW | One command, done |
| Write integration tests for edge cases | DEEP | Requires understanding failure modes |
| Copy-paste a boilerplate config | SHALLOW | Template it, don't craft it |
| Architect a database migration strategy | DEEP | Novel, high-stakes, irreversible |
| Update a version number | SHALLOW | Trivial, automate next time |

## Anti-patterns to Watch For

- Treating ALL work as deep (perfectionism disguised as depth)
- Using shallow classification as an excuse to skip necessary maintenance
- Spending 10 minutes classifying a 30-second task (meta-work trap)
- Eliminating shallow work that actually needs to happen (it still needs to get done)
- Confusing "hard" with "deep" — some hard things are still shallow (manual data entry)

## Output

When applying this skill, produce:
1. A classified task list (each item marked DEEP or SHALLOW)
2. The recommended execution order (deep first, shallow batched)
3. The shallow work budget for this session
4. Any shallow work that should be automated/eliminated entirely
5. The depth ratio check: "Am I spending 80%+ on deep work?"
