# 0001. Record Architecture Decisions

- Status: Accepted
- Date: 2026-11-27

## Context

Decisions about how these dotfiles are assembled and deployed must outlive any single session, agent's memory, or issue tracker entry. Future contributors (human or agent) need to read why things are the way they are, not reverse-engineer them.

## Decision

We record architecture decisions as ADRs in `docs/adr/NNNN-kebab-title.md`, using the format below, and keep each accepted ADR current by amending it in place.

## Consequences

Every structural choice gets a durable, reviewable record. ADRs are read at the start of work that touches the decided area.

```md
# NNNN. Title in Title Case

- Status: Proposed | Accepted | Superseded by [NNNN](NNNN-title.md)
- Date: YYYY-MM-DD
- Amended: YYYY-MM-DD, <what changed>, only when the decision or its consequences change after acceptance
- Issue: <tracker key or link, if any>

## Context
The forces at play: the problem, constraints and facts that make a decision necessary. No solution yet.

## Decision
"We will …", stated actively and specifically.

## Options Considered
- Option A: one line on why it lost.
- Option B: …

## Consequences
What becomes easier, what becomes harder, and any follow-up work.
```
