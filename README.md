# AI Engineering Workflow Lab

An exploration workspace for an AI-assisted engineering workflow:

```text
context retrieval → task planning → code/change review → evaluation → traceability
```

The goal is not another autonomous coding demo. It is a trustworthy engineering loop that helps a human make better changes in unfamiliar, high-context codebases—and leaves behind evidence for why a change was made and how it was evaluated.

## Why this matters

Modern coding agents can generate changes quickly. The difficult parts of software engineering remain:

- retrieving the right context without overwhelming the engineer or model;
- turning an ambiguous goal into an auditable plan;
- reviewing changes against architectural and product constraints;
- evaluating behavior, quality, and risk; and
- preserving a durable trail from intent to outcome.

## Initial architecture

```text
Repository + task
       │
       ▼
Context graph and retrieval
       │
       ▼
Plan with assumptions, constraints, and acceptance criteria
       │
       ▼
Human-guided implementation and code/change review
       │
       ▼
Evaluation: tests, static checks, scenario checks, and human review
       │
       ▼
Traceability ledger: task → evidence → plan → change → evaluation
```

## Working documents

- [Problem framing](docs/01-problem-framing.md)
- [Architecture sketch](docs/02-architecture-sketch.md)
- [Novel-architecture connection](docs/03-novel-architecture-connection.md)

## Current status

Discovery only. We will validate the problem and decide an MVP before selecting a stack or implementing agents.
