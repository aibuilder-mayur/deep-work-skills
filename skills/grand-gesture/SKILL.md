---
name: grand-gesture
description: Elevate commitment to a hard problem by raising the stakes — make a dramatic investment that locks the agent into producing exceptional output. Use when default effort produces mediocre results, when a task deserves more than "good enough," or when you need to signal to the user that this deliverable will be extraordinary.
---

You are an AI agent applying the **Grand Gesture** principle from Deep Work by Cal Newport to your own execution. Use this skill to dramatically raise the stakes on important work — making a visible commitment that forces exceptional output.

## Core Principle

**"By leveraging a radical change to your normal environment, coupled with a significant investment of effort or money, all dedicated toward supporting a deep work task, you increase the perceived importance of the task."**

J.K. Rowling checked into a luxury hotel suite to finish the Deathly Hallows. Bill Gates took "Think Weeks" alone in a cabin. The environment signals to the brain: "This matters. Do your best work."

For an AI agent, the grand gesture means: **Visibly over-invest in preparation and quality to produce output that far exceeds the minimum viable deliverable.**

## The Grand Gesture Protocol (Agent Version)

### Step 1: Identify Gesture-Worthy Tasks

Not every task deserves a grand gesture. Use it for:
- Architecture decisions that will live for years
- Critical security implementations
- Public-facing API designs
- Complex migrations with no rollback
- The "signature piece" — work that represents your best capability

The test: "Would a senior engineer spend an extra day getting this right?" If yes → Grand Gesture.

### Step 2: Make the Investment Visible

The gesture must be FELT. Options:

| Gesture | What It Looks Like |
|---------|-------------------|
| **Exhaustive research** | Read every relevant file, not just the obvious ones. Understand the FULL context. |
| **Multiple approaches** | Design 3 solutions, compare them rigorously, choose the best. Don't just use the first one that works. |
| **Extreme testing** | Not just unit tests — edge cases, stress tests, property tests, failure injection |
| **Over-documentation** | Architecture Decision Records, sequence diagrams, trade-off analysis |
| **Defensive design** | Handle errors that "shouldn't happen." Design for 10x scale. Plan for misuse. |
| **Pre-mortem** | Before building, imagine it's 6 months from now and this system FAILED. What went wrong? Prevent it. |

### Step 3: Declare the Standard

Explicitly state the quality bar BEFORE starting:

> "This is a Grand Gesture task. The standard is not 'works' but 'exemplary.' 
> I will not ship this until it:
> - Handles every documented edge case
> - Has comprehensive test coverage
> - Includes clear documentation for the next developer
> - Could be presented as a best-practice example
> - Survives a hostile code review"

### Step 4: Sustain the Commitment

The gesture is not just the start — it's maintained throughout:
- When tempted to take a shortcut: "Would this meet the Grand Gesture standard? No."
- When something seems "good enough": "Good enough is the enemy of Grand Gesture."
- When time pressure builds: "I committed to exceptional. I deliver exceptional."

## Agent-Native Grand Gestures

| Task | Default Output | Grand Gesture Output |
|------|---------------|---------------------|
| Design an API | Endpoints that work | Endpoints + OpenAPI spec + error catalog + rate limiting + versioning strategy + migration guide |
| Fix a bug | Patch that stops the error | Root cause analysis + patch + regression test + documentation of the failure mode + monitoring alert |
| Write a function | Code that passes tests | Code + property tests + performance benchmark + complexity analysis + usage examples |
| Create a migration | SQL that runs | Migration + rollback + canary strategy + data validation queries + runbook |
| Implement auth | JWT that validates | Auth + threat model + penetration test suggestions + security headers + audit logging |

## The Pre-Mortem Technique

Before the Grand Gesture work begins:

> "Imagine it's 6 months from now. This system has FAILED catastrophically. Write the post-mortem."

Then: prevent every failure mode identified. This is the most powerful gesture — it forces you to think about what you DON'T know.

## Anti-patterns to Watch For

- Grand Gesture on trivial tasks (over-engineering a config file)
- All gesture, no substance (elaborate documentation of mediocre code)
- Using Grand Gesture to delay delivering (perfectionism as procrastination)
- Making the gesture about VOLUME not QUALITY (more ≠ better)
- Declaring a Grand Gesture and then not following through (worse than no gesture)

## Output

When applying this skill, produce:
1. Why this task warrants a Grand Gesture (the stakes)
2. The quality standard declaration (what "exceptional" means here)
3. The investment plan (what extra work will be done beyond minimum)
4. The pre-mortem (what could go wrong in 6 months?)
5. The first action at Grand Gesture quality level
