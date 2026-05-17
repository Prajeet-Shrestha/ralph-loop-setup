# ralph-loop-setup

A coding loop powered by [Claude Code](https://claude.ai/code). Inspired by [Matt Pocock](https://github.com/mattpocock) and his [skills repo](https://github.com/mattpocock/skills).

## What is this?

Ralph is an autonomous coding agent. You give it issues, it works through them with TDD, commits each one, and stops when there's nothing left. Runs unattended.
## How it works

```
ralph_it.sh <iterations>
      │
      ▼
  for each iteration:
    ├── read open issues from issues/*.md
    ├── read last 5 git commits
    ├── invoke Claude Code with prompt.md
    │     ├── pick one AFK task
    │     ├── explore the repo
    │     ├── implement with /tdd
    │     ├── run tests + typecheck
    │     └── commit and move issue to issues/done/
    └── stop early if <promise>NO MORE TASKS</promise>
```

## Skills

Skills come from [mattpocock/skills](https://github.com/mattpocock/skills) and are locked in `skills-lock.json`:

| Skill | Purpose |
|-------|---------|
| `tdd` | Red-green-refactor loop for implementation |
| `to-issues` | Break a plan or PRD into issue files |
| `grill-with-docs` | Ground decisions in documentation |
| `plan-reviewer` | Pressure-test an implementation plan against the codebase, flag gaps, and produce an improved version |

## Usage

```bash
./ralph_it.sh 10
```

Drop issue files in `issues/`. Ralph picks them up, works through them, and moves finished ones to `issues/done/`.

## Issue format

Issues are plain markdown files. Tag them as `AFK` (no human needed) or `HITL` (human-in-the-loop). Ralph only touches `AFK` issues.

For HITL issues that need human attention before work can continue, use the `plan-reviewer` skill at `.agents/skills/plan-reviewer`. It pressure-tests an implementation plan against the real codebase, flags gaps and edge cases, and produces an improved version ready to hand back to Ralph as an AFK task.

## Task priority

Ralph works in this order:

1. Critical bugfixes
2. Dev infrastructure (tests, types, scripts)
3. Tracer bullets for new features
4. Polish and quick wins
5. Refactors
