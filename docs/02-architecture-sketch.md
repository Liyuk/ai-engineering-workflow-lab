# Architecture sketch

## Core objects

| Object | Purpose |
| --- | --- |
| Task | The requested outcome, constraints, and owner. |
| Evidence | Repository files, history, tests, and approved documentation used to reason. |
| Context packet | Curated evidence with relevance and confidence. |
| Plan | Proposed change boundaries, assumptions, risks, and acceptance criteria. |
| Change set | The implementation diff and associated decisions. |
| Evaluation record | Test, static-analysis, scenario-review, and human-review results. |
| Traceability record | Links the preceding objects into one auditable chain. |

## Workflow contracts

### 1. Context retrieval

Input: task plus repository state.

Output: a small, cited context packet. It must separate evidence from inference and identify gaps rather than fabricate certainty.

### 2. Task planning

Input: the context packet.

Output: a plan that names the intended change boundary, alternatives rejected, risks, acceptance criteria, and approval points.

### 3. Code and change review

Input: plan plus change set.

Output: findings categorized by severity and linked back to relevant acceptance criteria or architectural constraints.

### 4. Evaluation

Input: plan and change set.

Output: reproducible verification results. An evaluation failure is evidence, not a reason to rewrite history.

### 5. Traceability

Input: every preceding artifact.

Output: a durable graph or ledger that answers why a change exists and what evidence supports confidence in it.

## Design principles

- Human approval at consequential boundaries.
- Evidence before inference.
- Progressive context rather than indiscriminate repository ingestion.
- Evaluation aligned to the plan, not generic test output alone.
- Local-first and inspectable artifacts.
