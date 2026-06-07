# Deep Work Skills for Claude Code

> **"Who you are, what you think, feel, and do, what you love — is the sum of what you focus on."** — Cal Newport

Converted Cal Newport's *Deep Work* (3M+ copies sold) into 9 slash-command skills for Claude Code. Your AI agent now operates with the same focus discipline that produced groundbreaking academic papers, bestselling books, and world-class software.

Stop your AI from doing shallow busywork. Make it think deeply.

![Deep Work Skills Banner](assets/banner.png)

---

## The 9 Skills

| Command | Concept | What It Does |
|---------|---------|-------------|
| `/deep-work` | Deep Work Mode | Locks the agent into sustained, distraction-free execution on a single hard problem |
| `/attention-residue` | Attention Residue Guard | Prevents prior-task contamination when switching contexts |
| `/shallow-filter` | Shallow Work Filter | Classifies operations as deep/shallow, ruthlessly prioritizes depth |
| `/time-block` | Time Blocking | Structures execution into fixed-purpose blocks with explicit boundaries |
| `/productive-meditation` | Productive Meditation | Pure reasoning before action — think deeply, then act precisely |
| `/grand-gesture` | Grand Gesture | Raises the stakes to produce extraordinary output, not just "good enough" |
| `/drain-shallows` | Drain the Shallows | Batch-processes all shallow work in one pass, protects deep work time |
| `/craftsman` | Craftsman Approach | Evaluates tools/libraries with craftsman rigor — adopt only what substantially helps |
| `/shutdown` | Shutdown Ritual | Complete session close-out with zero open loops and clear re-entry points |

---

## Why This Works

Traditional AI agents suffer from:
- **Scatter**: Jumping between tasks without sustained focus
- **Shallow execution**: Producing "works but fragile" output instead of "deeply considered"
- **Tool addiction**: Reaching for 15 file reads before understanding the problem
- **Scope drift**: "While I'm here, let me also..." until nothing is finished well
- **No closure**: Sessions end mid-thought with no re-entry plan

Deep Work Skills fix this by giving the agent **operational philosophy** — not just instructions, but an identity that drives consistently excellent behavior.

---

## Installation

### From Claude Code Plugin Marketplace

```bash
/plugin marketplace add aibuilder-mayur/deep-work-skills
/plugin install deep-work
```

### Manual Installation

```bash
git clone https://github.com/aibuilder-mayur/deep-work-skills.git ~/.claude/plugins/deep-work
```

---

## Usage Examples

### Starting a complex implementation
```
/deep-work

> Deep Work Declaration:
> Target: Implement rate-limiting middleware with sliding window algorithm
> Scope Boundary: NOT touching auth or logging — only rate limiting
> Depth Metric: Handles burst traffic, distributed state, and graceful degradation
> Exit Condition: All tests pass including chaos scenarios
```

### Before switching tasks
```
/attention-residue

> Transition: Backend Python API → Frontend React Component
> Residue Risk: HIGH — server-side patterns may leak into client code
> Context Purge: Releasing Flask patterns, loading React conventions
> Fresh Assumptions: Client-side state management, component lifecycle, hooks
```

### Choosing a technology
```
/craftsman

> Core Success Factors: Reliability, Developer Experience, Deployment Simplicity
> Tool Under Evaluation: Kubernetes
> Positive Impact: Reliability (substantial), DX (marginal), Deployment (negative)
> Minimalist Alternative: Single server + systemd + health checks
> Verdict: REJECT — complexity cost exceeds reliability gain at current scale
```

### Ending a session
```
/shutdown

> Open Loops: 3 captured, 1 closed, 2 planned, 0 dropped
> Accomplishments: Auth middleware complete, tests passing, API documented
> First Action Next Session: Run integration tests against staging database
> Shutdown Declaration: Complete. All context captured. Safe to resume.
```

---

## Design Philosophy

### Zero Fluff, All Signal
Every skill translates directly into agent behavior. No motivational quotes without operational directives. No "try to focus more" — instead: "Here's the exact protocol."

### Agent-Native, Not Human-Adapted
These skills don't ask an AI to pretend it's Cal Newport. They translate Newport's insights into agent-operational terms:
- "Distraction-free environment" → scope boundaries and operation budgets
- "Deep work scheduling" → block-structured execution with exit conditions  
- "Tool selection" → dependency evaluation with craftsman rigor

### Stack-Agnostic
Uses placeholders like `[target_module]`, `[test_command]`, `[dependency_manifest]`. Works with Python, TypeScript, Rust, Go — any language, any framework.

### Composable
Skills work independently OR together:
1. `/shallow-filter` → identify what needs deep work
2. `/time-block` → structure the session
3. `/deep-work` → execute the hard blocks
4. `/drain-shallows` → batch the easy stuff
5. `/shutdown` → close out cleanly

---

## The Deep Work Hierarchy

```
┌─────────────────────────────────────────────────┐
│              IDENTITY LAYER                       │
│    "I am an agent that produces deep work"       │
├─────────────────────────────────────────────────┤
│              STRATEGY LAYER                       │
│    /time-block  /shallow-filter  /craftsman      │
├─────────────────────────────────────────────────┤
│              EXECUTION LAYER                      │
│    /deep-work  /productive-meditation            │
│    /grand-gesture  /drain-shallows               │
├─────────────────────────────────────────────────┤
│              TRANSITION LAYER                     │
│    /attention-residue  /shutdown                  │
└─────────────────────────────────────────────────┘
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. The core principle: if it doesn't translate into concrete agent behavior, it doesn't belong here.

---

## License

MIT — Use freely. Build on it. Ship deep work.

---

## Inspiration

Based on *Deep Work: Rules for Focused Success in a Distracted World* by Cal Newport. If you haven't read the book, read the book. Then come back and use these skills to make your AI agent embody its principles.

**"The ability to perform deep work is becoming increasingly rare at exactly the same time it is becoming increasingly valuable in our economy."**

Make your agent one of the rare ones.
