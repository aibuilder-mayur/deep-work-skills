# Contributing to Deep Work Skills

Thanks for your interest in contributing! This project translates Cal Newport's *Deep Work* into actionable AI agent skills.

## Core Principle

**If it doesn't translate into concrete agent behavior, it doesn't belong here.**

We don't want:
- Motivational quotes without operational directives
- Generic productivity advice
- Human-specific rituals that don't map to agent execution
- Fluffy "mindset" content without a protocol

We want:
- Specific behavioral protocols agents can follow
- Clear input → process → output patterns
- Measurable quality improvements
- Anti-patterns that prevent misuse

## How to Contribute

### Adding a New Skill

1. Create a new directory under `skills/` with a kebab-case name
2. Add a `SKILL.md` file with the standard format:

```markdown
---
name: skill-command-name
description: One sentence explaining when to use this skill.
---

[Skill content following the standard structure]
```

3. Every skill MUST have:
   - A "Core Principle" section with the Newport quote/concept
   - An "Agent Version" protocol (how the agent applies this)
   - An "Agent-Native Examples" section (concrete, not abstract)
   - An "Anti-patterns" section (what NOT to do)
   - An "Output" section (what the skill produces when invoked)

### Improving an Existing Skill

- Add more agent-native examples
- Identify new anti-patterns from real usage
- Improve the protocol steps for clarity
- Add stack-specific examples (while keeping the core stack-agnostic)

### Pull Request Guidelines

- One skill per PR
- Include a usage example showing the skill in action
- Test with Claude Code before submitting
- Keep the tone direct and operational — no fluff

## Style Guide

- Use tables for comparisons
- Use code blocks for structured output
- Use > blockquotes for Newport quotes only
- Use **bold** for key terms on first use
- Use CAPS for emphasis sparingly (NEVER, ALWAYS, NOT)
- Avoid emojis
- No first person ("I think...") — write as protocol documentation

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
