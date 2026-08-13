# CanonLoom connection

## Finding

[CanonLoom](../../canonloom) is not merely a comparable use case. It is an implemented, domain-specific instance of the same deeper production protocol:

```text
intent → bounded context → contract/plan → candidate output → evidence-backed review → human approval → settled state + trace
```

Its most important contribution is a set of boundaries that are equally valuable for software work:

- an AI proposal is not an approved fact;
- a review finding is not a change;
- a candidate output cannot promote itself;
- each settled state change requires evidence and explicit human approval.

## Concrete mapping

| CanonLoom protocol | AI engineering workflow equivalent |
| --- | --- |
| Author intent and content boundaries | Product task, business goal, constraints, and non-goals |
| Canon and narrative state | Repository facts, architectural decisions, interfaces, and operational constraints |
| Chapter contract and beat sheet | Change plan, decision record, implementation steps, and acceptance criteria |
| Context package with provenance | Cited context packet from code, docs, history, tests, and tickets |
| Candidate draft | Proposed patch or change set |
| Deterministic checks and reviewers | Tests, static checks, architectural review, security/reliability review, and scenario checks |
| Author selection and S6 settlement | Human approval, merge/deploy decision, and a change/decision record |
| Settlement trace and state delta | Traceability ledger linking task → evidence → plan → change → evaluation → decision |

## What should transfer

1. **File-first, agent-independent protocol.** CanonLoom stores the durable state in readable artifacts rather than a model's hidden memory.
2. **Bounded context with provenance.** Retrieval must record both included evidence and the reason it was selected.
3. **Candidate versus approved state.** An agent may propose architecture changes or edits, but cannot silently establish project truth.
4. **Separate generation, review, and approval flows.** A review cannot modify code by itself; an implementation cannot approve itself.
5. **Resumable stages and trace logs.** Failures, open loops, and handoffs remain inspectable instead of being lost in chat history.

## What should remain domain-specific

CanonLoom's narrative entities—character, timeline, reveal, beat, style profile, and reader promise—should not be generalized into engineering abstractions. Engineering needs its own domain model for repository topology, interfaces, runtime behavior, ownership, risk, tests, and deployment boundaries.

Engineering also has a stronger deterministic evaluation layer: compilation, tests, linting, static analysis, dependency checks, and controlled scenario tests. Narrative evaluation instead must preserve authorial intent and rely more heavily on explicit rubrics and editorial review.

## Product relationship

The workflow lab should not become a generic rewrite of CanonLoom. CanonLoom remains a focused long-form narrative product. This project should treat CanonLoom as a proven reference architecture and extract only a small shared conceptual kernel: evidence, plan, candidate, finding, decision, and settlement trace.
