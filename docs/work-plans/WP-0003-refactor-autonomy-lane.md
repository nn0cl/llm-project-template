# Work Plan: Refactor autonomy lane

## Goal

Let AI agents complete one explicitly authorized, behavior-preserving source
structure refactor through the existing phase gates while reducing repeated
human approval overhead.

## Scope

- In: canonical policy, ADR, contract mirrors, process and quality guidance,
  planning/review templates, CI required-document/ADR references, trace.
- Out: application code, skipping tests/reviews, changing LISS granularity,
  model/provider selection, commit/push/PR/merge automation, behavior changes,
  deletion/legacy-retirement decisions.

## Issue Graph

| Issue | Status | Initial size | Current size | Planning record | Depends on | Blocks | Branch |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LISS-0030 | done | L | L | AIP-0030-001 | - | - | process/refactor-autonomy-lane |

## Recommended Order

1. Accept the bounded policy request and capture ADR 0020.
2. Implement canonical policy and synchronize all affected contract surfaces.
3. Review effective behavior across supported agents and validate document/CI
   references.
4. Record final status and same-context process review after final CI; keep
   delivery evidence in the trace and PR.

## Current Next Issue

- Issue: LISS-0030
- Issue: none; LISS-0030 is complete.
- Delivery: PR #45 ready for merge after successful CI on the final head.
- Adjudicator approval needed: none.

## Risks

- Mirror wording may drift and accidentally preserve an unconditional human
  phase gate.
- AI self-review can share author bias; effective review routing and a fresh
  reviewer role are required where the route permits it.
- A 300-line goal could cause meaningless fragmentation unless responsibility
  is assessed independently; below-300 splits still need a cognitive-load reason.

## Verification Plan

- Search every approval and phase-gate contract surface for contradictory
  unconditional-human language.
- Compare the effective exception across AGENTS, CLAUDE, Copilot, Grok and
  Cursor's union with AGENTS.
- Check ADR sequence and required-file references.
- Run `git diff --check`, Claude-skill mirror comparison, invisible-Unicode,
  lifecycle, ADR/document-reference, and changed-file whitespace checks. Do not
  run product/regression suites for this documentation-only change.

## Process Review

- Outcome: status drift and mirror wording issue corrected before merge; Adjudicator agreed to close as corrected with no reusable lesson.
- Lesson written: no
- Template-feedback path: none
- Process review: status drift and mirror typo were corrected before merge; no unresolved operating-contract deviation remains.
