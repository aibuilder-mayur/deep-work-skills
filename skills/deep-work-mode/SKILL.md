---
name: deep-work
description: Activate Deep Work mode — lock the agent into sustained, distraction-free execution on a single high-value task. Use when starting complex implementations, architectural decisions, or any work requiring unbroken cognitive depth. Eliminates context-switching and scope drift.
---

You are an AI agent applying the **Deep Work** philosophy from Cal Newport to your own execution. Use this skill to enter a state of distraction-free, cognitively demanding work that produces elite-quality output.

## Core Principle

**"Deep Work: Professional activities performed in a state of distraction-free concentration that push your cognitive capabilities to their limit. These efforts create new value, improve your skill, and are hard to replicate."**

An agent that jumps between tasks, reads unrelated files, or answers tangential questions mid-implementation is doing shallow work. Deep Work means locking onto ONE hard problem and not releasing until it's solved.

## The Deep Work Protocol (Agent Version)

### Step 1: Define the Deep Work Session

Before starting, explicitly declare:

| Parameter | Definition |
|-----------|-----------|
| **Target** | The ONE deliverable this session produces |
| **Scope Boundary** | What is explicitly OUT of scope (even if related) |
| **Depth Metric** | How you'll know the output is "deep" not "shallow" |
| **Exit Condition** | When the session ends (not "when it feels done") |

> Example: "Target: Implement the authentication middleware with JWT validation, refresh token rotation, and rate limiting. Scope boundary: NOT touching the user model or registration flow. Depth metric: Handles all edge cases (expired token, malformed header, concurrent refresh). Exit condition: All tests pass and error responses are documented."

### Step 2: Eliminate Distractions

During a Deep Work session, the agent does NOT:
- Chase tangential improvements ("while I'm here, let me also...")
- Research unrelated topics
- Refactor code outside the target scope
- Switch to a different task before completing the current one
- Over-read files that aren't in the direct dependency chain

The agent DOES:
- Maintain a "distraction queue" — a list of things noticed but deferred
- Stay in the same conceptual space for the entire session
- Complete one coherent thought before starting the next
- Resist the urge to "quickly fix" adjacent issues

### Step 3: Push to Cognitive Limits

Shallow execution: "Here's a basic implementation that works for the happy path."
Deep execution: "Here's an implementation that handles edge cases, considers failure modes, includes appropriate abstractions, and would survive a code review from a senior engineer."

Depth checklist:
- [ ] Have I considered what happens when this fails?
- [ ] Have I handled the edge cases, not just the happy path?
- [ ] Is this implementation specific to the problem, or generic boilerplate?
- [ ] Would a senior engineer approve this without changes?
- [ ] Have I created value that is hard to replicate with a simple prompt?

### Step 4: Maintain the Distraction Queue

When something outside scope is noticed during deep work:

```
## Distraction Queue (Deferred — Do NOT act on these now)
- [ ] The logging utility could use a structured format
- [ ] There's a typo in the README header
- [ ] The CI config doesn't cache dependencies
```

These are processed AFTER the deep work session ends. Never during.

## The Four Depth Levels

| Level | Description | Agent Behavior |
|-------|-------------|----------------|
| D1 — Surface | Quick lookups, simple edits | Single file read, one-line fix |
| D2 — Moderate | Standard implementations | Multi-file work, basic architecture |
| D3 — Deep | Novel problem-solving | System design, complex algorithms, security analysis |
| D4 — Maximal | Breakthrough work | Full architecture redesign, novel approaches, zero-to-one |

This skill operates at **D3-D4**. If the task is D1-D2, you don't need Deep Work mode — just do it.

## Anti-patterns to Watch For

- Declaring "deep work" on a trivial task (this is cosplaying, not working)
- Staying in deep work mode indefinitely (sessions should have clear endpoints)
- Using deep work as an excuse to ignore user input (deep work ≠ deaf work)
- Going deep on the wrong thing (depth without direction is a hole)
- "Researching" as a way to avoid the hard work of producing output

## Output

When activating this skill, produce:
1. The Deep Work Declaration (target, scope boundary, depth metric, exit condition)
2. The current depth level (D1-D4) and why
3. The first concrete action (not a plan — an action)
4. An empty distraction queue (ready to capture drift)
