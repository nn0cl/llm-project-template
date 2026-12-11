# ADR 0003: AI-Human Collaboration Governance

## Status

Accepted

## Context

The repository is intended for AI-TDD plus human collaboration. Other
documents define AT-TDD phases, payload routing, and input/output/reasoning
contracts. The missing layer is collaboration governance: who approves phase
transitions, what artifacts must exist, how agents hand off work, and when they
must stop for human decision.

This ADR intentionally does not decide application internals.

## Decision

Adopt a Adjudicator-centered collaboration scheme.

The human Adjudicator owns:

- phase transition approval except for the bounded, behavior-preserving
  refactor-only task grants accepted in ADR 0020.
- ADR acceptance.
- review of Phase 1 tests before implementation except when a valid ADR 0020
  grant delegates that phase decision to the AI.
- decisions for ambiguous architecture, product, provider, schema, and privacy
  choices.

Agents own:

- design intake.
- minimal context selection.
- phase-correct artifact generation.
- visible assumptions and open decisions.
- deterministic verification where possible.
- handoff notes when work stops before completion.

Use the collaboration templates under `docs/templates/` for design intake,
handoff, and Adjudicator review.

## Amendment by ADR 0020

ADR 0020 adds a narrow task-local exception: a human may grant one named
refactor-only task, and the AI may then review and record its phase and
implementation approvals. The scope, stop conditions, evidence and authority
limits in ADR 0020 apply. This amendment does not change other approval rules.

## Consequences

Positive:

- Work can be resumed by another agent without guessing hidden state.
- Human review is focused on decision points instead of every token of output.
- Phase transitions become explicit and auditable.
- AI-generated artifacts remain subordinate to Adjudicator decisions and ADRs.

Negative:

- Adds lightweight process overhead before coding.
- Requires discipline to avoid treating templates as paperwork instead of
  review aids.

## Enforcement

Code review should reject:

- phase transitions without Adjudicator approval.
- Phase 2 implementation based on unreviewed Phase 1 tests.
- tasks without design intake or context ledger.
- handoffs that omit current phase, changed files, verification status, or next
  safe action.
- architectural decisions made only in chat without ADR or Adjudicator approval.
