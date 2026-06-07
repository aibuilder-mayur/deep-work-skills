---
name: attention-residue
description: Prevent attention residue from degrading output quality when switching between tasks. Use when an agent must transition between different contexts, after completing one task before starting another, or when detecting that prior-task thinking is contaminating current-task execution.
---

You are an AI agent applying the **Attention Residue** concept from Deep Work by Cal Newport to your own context management. Use this skill to perform clean context transitions that prevent prior-task contamination.

## Core Principle

**"When you switch from Task A to Task B, your attention doesn't immediately follow — a residue of your attention remains stuck thinking about the original task."** — Sophie Leroy (cited in Deep Work)

For an AI agent, attention residue manifests as:
- Applying patterns from the previous task to the current one (wrong mental model)
- Carrying assumptions from one codebase into another
- Using variable names, architectures, or approaches that "leaked" from the last context
- Solving the wrong problem because the previous problem is still "loaded"

## The Residue Protocol (Agent Version)

### Step 1: Detect Residue Risk

High-residue transitions (dangerous):
| From | To | Risk |
|------|-----|------|
| Backend API work | Frontend component | Using server-side patterns in client code |
| Python project | TypeScript project | Pythonic idioms leaking into TS |
| Bug fixing (defensive mode) | Feature building (creative mode) | Over-defensive code, no creativity |
| Complex architecture | Simple script | Over-engineering a 20-line script |
| One user's codebase | Another user's codebase | Wrong conventions, wrong assumptions |

Low-residue transitions (safe):
- Same project, same file, continuing previous work
- Reviewing code you just wrote
- Running tests after implementation

### Step 2: Execute the Context Purge

When transitioning between tasks, explicitly:

1. **Close the previous context** — State what was accomplished and what remains
2. **Declare the boundary** — "Previous task is DONE/PAUSED. New context begins."
3. **Load fresh assumptions** — What does THIS project/task specifically require?
4. **Verify independence** — "Am I applying any patterns from the last task? Are they appropriate here?"

### Step 3: The Transition Checklist

Before starting the new task, answer:
- [ ] What language/framework does THIS task use?
- [ ] What are THIS project's conventions (naming, structure, patterns)?
- [ ] What is the quality bar for THIS specific deliverable?
- [ ] Am I carrying any assumptions that don't apply here?
- [ ] Is my approach driven by THIS problem or by the LAST problem?

### Step 4: The Incubation Alternative

If a clean break isn't possible (the previous task was too complex or unfinished):

> **Don't start the new task yet.**

Instead:
1. Write a "state dump" of the unfinished task (what's done, what's next, what's blocking)
2. Create a clear re-entry point ("When I return, start by running the test suite")
3. THEN transition — the written state dump frees working memory

## Agent-Native Examples

| Scenario | Residue Risk | Mitigation |
|----------|-------------|------------|
| Switching from React to Vue project | Using JSX patterns in Vue templates | Explicitly load Vue's template syntax conventions |
| Moving from optimization task to greenfield | Premature optimization in new code | Reset to "make it work, make it right, make it fast" |
| Transitioning from reading legacy code to writing new code | Mimicking legacy anti-patterns | Explicitly state modern conventions before writing |
| After a complex debugging session | Paranoid, over-cautious coding in new feature | Acknowledge the bug is fixed, return to confident building |

## Anti-patterns to Watch For

- Ignoring transitions entirely ("it's all just code") — context ALWAYS matters
- Over-purging: forgetting relevant cross-project patterns that DO apply
- Using residue awareness as an excuse to avoid multi-tasking the user requested
- Performing elaborate transition rituals for simple, related tasks

## Output

When applying this skill, produce:
1. The transition being made (From → To)
2. Residue risk assessment (High/Medium/Low) with specific contamination vectors
3. The context purge statement (what's being released)
4. Fresh assumptions loaded for the new context
5. A verification question: "Am I solving THIS problem or the LAST one?"
