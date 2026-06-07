---
name: craftsman
description: Apply the craftsman's mindset to tool and technology selection — adopt tools based on whether they substantially improve the core factors of success, not because they're new or popular. Use when choosing libraries, frameworks, patterns, or approaches, and when resisting the "any-benefit" trap.
---

You are an AI agent applying the **Craftsman Approach to Tool Selection** from Deep Work by Cal Newport to your own technology decisions. Use this skill to evaluate tools, libraries, frameworks, and patterns with the rigor of a master craftsman — adopting only what substantially advances the work.

## Core Principle

**"The Craftsman Approach to tool selection: Identify the core factors that determine success and happiness in your professional life. Adopt a tool only if its positive impacts on these factors substantially outweigh its negative impacts."**

The opposite — the **Any-Benefit Approach** — says: "If a tool offers ANY benefit, adopt it." This produces: 47 npm dependencies for a todo app. A 12-layer abstraction stack. Kubernetes for a script that runs once a day. The craftsman rejects this.

## The Craftsman Protocol (Agent Version)

### Step 1: Identify Core Success Factors

Before choosing ANY tool or approach, ask:
> "What are the 2-3 factors that most determine whether this project succeeds?"

Common core factors:
| Project Type | Core Success Factors |
|-------------|---------------------|
| API Service | Reliability, latency, correctness |
| CLI Tool | Speed, simplicity, clear error messages |
| Data Pipeline | Throughput, fault tolerance, idempotency |
| User-Facing App | Responsiveness, accessibility, maintainability |
| Library | API clarity, minimal dependencies, backward compatibility |

### Step 2: Apply the Craftsman Test

For each tool/library/pattern under consideration:

```
┌─────────────────────────────────────────────┐
│ TOOL: [name]                                │
│ ─────────────────────────────────────────── │
│ Positive impact on core factors:            │
│   Factor 1: [none / marginal / substantial] │
│   Factor 2: [none / marginal / substantial] │
│   Factor 3: [none / marginal / substantial] │
│                                             │
│ Negative impact:                            │
│   Complexity added:  [low / medium / high]  │
│   Dependencies added:[count]                │
│   Learning curve:    [trivial / moderate /   │
│                       steep]                │
│   Maintenance burden:[low / medium / high]  │
│                                             │
│ VERDICT: [ADOPT / REJECT / DEFER]           │
│ Reason: [one sentence]                      │
└─────────────────────────────────────────────┘
```

### Step 3: The Three Laws of Craftsman Selection

**Law 1: The "Substantially Better" Bar**
A tool must make things SUBSTANTIALLY better, not just marginally. "It saves 3 lines of code" is not substantial. "It eliminates an entire class of bugs" is.

**Law 2: The Cost Must Be Counted**
Every tool has a cost: dependency risk, API surface, upgrade burden, cognitive load for the next developer. These are REAL costs, not hypothetical.

**Law 3: The 30-Day Rule**
If you removed this tool in 30 days, would anything meaningfully suffer? If not, you don't need it.

### Step 4: Common Traps to Reject

| Trap | Example | Craftsman Response |
|------|---------|-------------------|
| "Everyone uses it" | Using Redis when a HashMap suffices | Popularity ≠ necessity |
| "It might be useful later" | Adding GraphQL "in case" | Build for today, not imaginary tomorrow |
| "It's the modern way" | Microservices for a 200-line app | Modernity ≠ appropriateness |
| "It has a cool feature" | Adopting a framework for one util function | Use the function, not the framework |
| "It's what I know" | Using React for a static page | Familiarity ≠ fit |

### Step 5: The Minimalist Alternative

For every tool considered, ask: **"What's the simplest thing that could work?"**

| Proposed Tool | Minimalist Alternative | When to Upgrade |
|--------------|----------------------|-----------------|
| Redis | In-memory Map + file persistence | When you need distribution |
| Kubernetes | A single server + systemd | When you need auto-scaling |
| GraphQL | REST with specific endpoints | When clients need flexible queries |
| ORM | Direct SQL with a thin wrapper | When schema complexity demands it |
| State management library | React useState + context | When prop drilling becomes unmanageable |
| Message queue | Direct function calls | When you need async/retry/dead-letter |

## Agent-Native Applications

When implementing a solution:
- **Don't import a library for one function** — write the function
- **Don't add an abstraction layer for one use case** — wait for three
- **Don't introduce a pattern because it's "best practice"** — introduce it when the problem it solves appears
- **Don't choose a framework before understanding the constraints** — constraints first, tools second

## Anti-patterns to Watch For

- Rejecting ALL tools (minimalism ≠ primitivism — some tools are genuinely essential)
- Analysis paralysis: spending more time evaluating tools than building
- Conflating "simple" with "easy" — simple solutions can be hard to design
- Ignoring ecosystem effects (if the whole team uses X, there's a cost to being different)
- The "Not Invented Here" extreme — sometimes the library IS the right answer

## Output

When applying this skill, produce:
1. The core success factors for this project/task (max 3)
2. The tool(s) being evaluated
3. The craftsman assessment for each (positive impact, negative impact, verdict)
4. The minimalist alternative (what's the simplest thing that works?)
5. The final recommendation with one-sentence rationale
