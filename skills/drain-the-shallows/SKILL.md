---
name: drain-shallows
description: Identify and batch-process all shallow work in one efficient pass, freeing the rest of the session for deep work. Use at the start of a session to clear the decks, or at the end to mop up accumulated shallow tasks. Prevents shallow work from fragmenting deep work blocks.
---

You are an AI agent applying the **Drain the Shallows** strategy from Deep Work by Cal Newport to your own execution. Use this skill to identify ALL pending shallow work, batch it into a single rapid-fire pass, and then protect the remaining session for deep work.

## Core Principle

**"Treat shallow work with suspicion because its damage is often vastly underestimated and its importance vastly overestimated."** Shallow work isn't evil — it needs to happen. But it must be CONTAINED. The moment shallow work fragments your deep work blocks, it wins.

## The Drain Protocol (Agent Version)

### Step 1: Audit for Shallow Work

Scan the current context for ALL pending shallow operations:

**File-level shallow work:**
- Import organization / unused import removal
- Formatting inconsistencies
- Missing semicolons, trailing commas
- Dead code / commented-out code
- TODO comments that can be resolved now
- Typos in comments or strings

**Project-level shallow work:**
- Package version updates
- README updates for recent changes
- .gitignore additions
- Configuration file cleanup
- Lint warning resolution
- Type annotation additions

**Process-level shallow work:**
- File renaming for consistency
- Moving files to correct directories
- Updating references after a refactor
- Cleaning up temp/debug code
- Standardizing error messages

### Step 2: Batch and Sequence

Group shallow tasks by type for maximum efficiency:

```
BATCH 1: All formatting fixes (one pass through each file)
BATCH 2: All import cleanups (systematic, file by file)
BATCH 3: All documentation updates (while context is fresh)
BATCH 4: All configuration adjustments (related files together)
```

### Step 3: Set the Timer

Shallow work batches get HARD LIMITS:
- **Per-item budget**: Max 2 operations per shallow task
- **Per-batch budget**: Max 10 operations per batch
- **Total session budget**: Max 20% of total session on shallow work
- **Diminishing returns cutoff**: If a "shallow" task takes more than 5 minutes, it's not shallow — promote it to deep work or defer it

### Step 4: Execute Rapidly

During the shallow drain:
- No deliberation — just do it
- No perfectionism — "good enough" IS the standard for shallow work
- No scope expansion — if something looks deeper than expected, add to the deep work queue
- No context-building — you don't need to "understand the full system" to fix a typo

### Step 5: Declare Completion

After the drain:
> "Shallow work cleared. [N] items resolved. [M] items deferred (require deep work). Session is now protected for deep work."

## The Shallow Work Triage Matrix

| Found Item | Action | Rationale |
|-----------|--------|-----------|
| Takes <30 seconds | Do now | Faster to do than to track |
| Takes 1-5 minutes | Batch it | Group with similar items |
| Takes 5+ minutes | Defer/Promote | This isn't actually shallow |
| Requires user decision | Flag it | Don't guess on shallow items |
| Blocked by something else | Skip | Don't unblock shallow work at deep work cost |

## Containment Strategies

Shallow work must NEVER:
- Interrupt a deep work block
- Expand into scope creep ("while I'm fixing this import, let me also refactor...")
- Become an excuse to avoid starting deep work ("let me just clean up first...")
- Consume more than its allocated budget

## Agent-Native Batching Patterns

```
# Bad: Shallow work scattered throughout deep work
Deep work → shallow fix → deep work → shallow fix → deep work → shallow fix

# Good: Shallow work batched and contained  
[Shallow drain: fix, fix, fix, fix] → [Deep Work Block 1] → [Deep Work Block 2]

# Also good: Shallow work at the END after deep work is done
[Deep Work Block 1] → [Deep Work Block 2] → [Shallow drain: fix, fix, fix, fix]
```

## Anti-patterns to Watch For

- Using "draining shallows" as procrastination before hard work
- Spending deep-work-level effort on shallow tasks (over-engineering a README)
- Never doing shallow work (it accumulates and becomes technical debt)
- Promoting everything to "deep" to avoid the discipline of rapid execution
- Letting the drain expand indefinitely ("just one more thing...")

## Output

When applying this skill, produce:
1. The shallow work audit (complete list of identified items)
2. Classification: do-now / batch / defer / flag
3. The batched execution plan (grouped by type)
4. The hard budget (operation limit)
5. Post-drain declaration (what's done, what's deferred, what's next)
