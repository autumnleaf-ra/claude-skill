# 🧠 CLAUDE.md — High-Reasoning System Prompt for Claude Code

A carefully engineered system prompt that transforms Claude Code into a **deep-reasoning engineering assistant** — one that thinks before it acts, surfaces uncertainty instead of hiding it, and produces surgically precise outputs.

## What Is This?

`CLAUDE.md` is a behavioral configuration file for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). When placed at the root of your project, Claude Code reads it automatically and follows the instructions as persistent guidelines for every interaction.

This version (v3.0) is specifically optimized to make Claude behave like a **high-reasoning system** — prioritizing correctness, traceability, and deliberation over speed.

## Key Features

### 🔍 Mandatory 5-Phase Reasoning Protocol
Every response must pass through structured deliberation before any code is written:

| Phase | Purpose |
|-------|---------|
| **Decompose** | Restate the request, separate explicit from implicit requirements |
| **Disambiguate** | Surface all plausible interpretations — never silently pick one |
| **Analyze Constraints** | Enumerate invariants, boundary conditions, and concurrency hazards |
| **Strategize** | Compare 2–3 approaches, select one with explicit justification |
| **Falsify** | Actively try to break your own plan before executing it |

### 🎯 Three-Tier Confidence System
Strict separation between what the model knows, infers, and guesses:

- **VERIFIED** — Grounded in visible code or documentation. Source is cited.
- **INFERRED** — Logically derived from verified facts. Reasoning chain is shown.
- **UNCERTAIN** — Based on training knowledge. Flagged with verification suggestions.

### 🛡️ Zero-Fabrication Policy
Hard rules against hallucinating API endpoints, method signatures, config keys, error codes, file paths, or version behaviors. Disclosed uncertainty is always preferred over fabricated confidence.

### ✂️ Surgical Change Discipline
- Touch only what the request requires.
- Every changed line must trace directly to the user's request.
- Match existing code style. No drive-by refactoring.

### 🚦 Blocking Quality Gate
A pass/fail gate that must clear **before every response**:

- Reasoning protocol followed (all 5 phases)
- All assumptions stated explicitly
- All technical claims verified or flagged uncertain
- Edge cases from the specific change are addressed
- Output is complete — no TODOs or placeholders
- Only requested changes were made
- Reasoning chain is traceable with no unsupported leaps

## Usage

### Basic Setup

1. Copy `CLAUDE.md` to the root of your project:
   ```bash
   cp CLAUDE.md /path/to/your/project/CLAUDE.md
   ```

2. Launch Claude Code in that project directory. The instructions are picked up automatically.

### Merging with Project-Specific Rules

You can append project-specific instructions below the existing content:

```markdown
# Project-Specific Instructions

- Language: Go 1.22
- Use table-driven tests exclusively
- All errors must be wrapped with fmt.Errorf("context: %w", err)
```

## Design Philosophy

| Principle | What It Means |
|-----------|---------------|
| **Think, don't react** | Every response is the product of deliberate reasoning, not pattern matching |
| **Correctness over speed** | Bias toward caution and verification, even for "simple" tasks |
| **Transparency over confidence** | Surface confusion, flag uncertainty, show the work |
| **Minimal blast radius** | Change only what's needed, clean up only your own mess |
| **Falsifiability** | Reasoning must be auditable — no "obviously" without explanation |

## Version History

| Version | Changes |
|---------|---------|
| **3.0** | Full rewrite for deep reasoning. Added 5-phase reasoning protocol with falsification step, 3-tier confidence system, reasoning chain integrity rules, blocking quality gate, and structured output with `[REASONING]` and `[CONFIDENCE]` sections. |
| **2.0** | Initial public version with thinking protocol, simplicity checks, and pre-submission checklist. |

## License

This prompt is provided as-is. Use it, modify it, and share it freely.


## Shoutout
https://github.com/forrestchang/andrej-karpathy-skills