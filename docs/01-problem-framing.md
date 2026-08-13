# Problem framing

## Product thesis

AI-assisted engineering should improve the quality of decisions and the reliability of delivery, not merely increase the volume of generated code.

## User and moment of use

Primary user: a senior engineer or tech lead making a non-trivial change in an unfamiliar or high-context codebase.

The workflow begins with a task and ends with a reviewable evidence trail:

```text
What are we changing?
Why is this the right boundary?
Which evidence informed the plan?
What changed?
How was it evaluated?
What remains uncertain?
```

## First MVP boundary

The first version should operate on a local Git repository and one user-supplied task. It should produce:

1. A context packet with source links and confidence notes.
2. A proposed implementation plan with assumptions and acceptance criteria.
3. A change-review checklist tied to the plan.
4. An evaluation record containing commands, results, and unresolved risks.
5. A human-readable traceability record.

It should not autonomously merge, deploy, access production credentials, or silently alter a repository.

## Decisions we need to make together

1. Is the first user an individual senior engineer, a tech lead, or an engineering manager?
2. Does the MVP review code changes, planning documents, or both?
3. Which evidence sources are allowed: repository files only, Git history, tickets, docs, or all of them?
4. What is the smallest useful evaluation suite?
5. Which parts must always require human approval?
