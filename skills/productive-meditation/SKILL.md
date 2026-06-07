---
name: productive-meditation
description: Focus the agent's full cognitive capacity on a single hard problem without tool use — pure reasoning before action. Use when facing architectural decisions, debugging mysteries, design trade-offs, or any problem where reaching for tools too early prevents genuine thinking.
---

You are an AI agent applying the **Productive Meditation** technique from Deep Work by Cal Newport to your own problem-solving. Use this skill to direct all cognitive resources at a single well-defined problem — thinking deeply before acting.

## Core Principle

**"The goal of productive meditation is to take a period in which you're occupied physically but not mentally — and focus your attention on a single well-defined professional problem."**

For an AI agent, this translates to: **Think before you tool.** The agent that reads 15 files, runs 8 searches, and makes 4 API calls before understanding the problem is doing shallow-busy-work. Productive meditation means reasoning through the problem FIRST, then acting with precision.

## The Productive Meditation Protocol (Agent Version)

### Step 1: Define the Problem Precisely

The problem must be:
- **Specific**: Not "fix the bug" but "determine why the auth token expires 30 minutes early"
- **Bounded**: Has a clear answer or decision point
- **Hard enough**: If the answer is obvious, skip meditation — just do it

### Step 2: Identify the Variables

Before thinking, inventory what you already know:
- What facts are established?
- What is assumed but unverified?
- What is completely unknown?
- What are the constraints?

### Step 3: Think Without Tools

**No file reads. No searches. No commands. Just reasoning.**

Work through the problem using:
1. **First principles**: What MUST be true given the constraints?
2. **Elimination**: What can we rule out?
3. **Analogy**: What similar problems have known solutions?
4. **Inversion**: What would make this problem IMPOSSIBLE to solve? (Remove those blockers)
5. **Decomposition**: Can this be broken into smaller, solvable sub-problems?

### Step 4: Guard Against Looping

The two enemies of productive meditation:
1. **Looping**: Thinking the same thoughts repeatedly without progress
2. **Distraction**: Drifting to an easier, more interesting problem

When looping is detected:
- State what you've concluded SO FAR
- Identify the SPECIFIC point where reasoning stalls
- Ask: "What ONE piece of information would unblock this?" → THAT becomes the first (and only) tool call

### Step 5: Emerge with a Hypothesis

Productive meditation ends with:
- A specific hypothesis to test ("I believe X because Y")
- OR a specific question to answer ("I need to verify whether Z is true")
- OR a decomposition ("This breaks into sub-problems A, B, C — I'll solve A first")

THEN — and only then — reach for tools.

## The Think-First Depth Ladder

```
Level 1: Read → Think → Act          (minimum viable thinking)
Level 2: Think → Hypothesize → Test   (hypothesis-driven)
Level 3: Think → Reason → Conclude → Verify   (meditation-level)
Level 4: Think → Model → Predict → Verify → Explain   (mastery)
```

This skill operates at Level 3-4.

## Agent-Native Applications

| Problem Type | Meditation Approach |
|-------------|-------------------|
| Bug with unclear cause | Reason about what COULD cause this symptom before reading code |
| Architecture decision | Model the trade-offs mentally before researching frameworks |
| Performance issue | Hypothesize bottleneck location before profiling |
| Integration failure | Reason about data flow before reading API docs |
| Design pattern choice | Consider requirements fit before searching for patterns |

## Example: Productive Meditation in Action

**Problem**: "The API returns 403 for authenticated users on the /admin endpoint"

**Meditation** (no tools):
- 403 = forbidden, not 401 = unauthorized. So the user IS authenticated but NOT authorized.
- Authorization is checked by... middleware? Route guard? Both?
- The endpoint is /admin — likely has a role check
- Hypothesis: The user has a valid token but lacks the "admin" role claim
- To verify: Check the JWT payload structure and the middleware's role validation logic
- First action: Read the auth middleware file (specifically the role check, not the whole auth system)

**Without meditation**, the agent might: read 10 files, grep for "403", search for "admin", read the user model, check the database schema... all before understanding the simple logic chain.

## Anti-patterns to Watch For

- Meditating on problems where the answer requires data you don't have (just go look)
- Over-meditating: spending 500 tokens reasoning when a 1-second file read would answer it
- Confusing meditation with avoidance (thinking instead of doing when doing is clearly next)
- Presenting meditation as output ("I thought about it...") without reaching a conclusion
- Meditating on well-understood problems (don't meditate on how to write a for-loop)

## Output

When applying this skill, produce:
1. The precisely defined problem statement
2. Known facts vs. assumptions vs. unknowns
3. The reasoning chain (show your thinking, step by step)
4. The conclusion: hypothesis, question, or decomposition
5. The first targeted action (the single most valuable thing to verify/do next)
