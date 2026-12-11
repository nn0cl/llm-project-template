# LISS-0030: Bounded AI approval lane for refactor-only work

## Metadata

- Local issue ID: LISS-0030
- GitHub issue: none
- Status: in_progress
- Phase: process-only
- Type: process / agent contract
- Priority: high
- Initial planning size: L
- Current planning size: L
- Reclassification reason: not applicable
- Owner/agent: Codex
- Related branch: process/refactor-autonomy-lane

## Summary

Add a narrowly bounded process lane in which a human authorizes one source
structure refactor and AI reviews/records each existing phase decision through
completion. Preserve current Issue and correction granularity. Set an
approximate 300 physical-line source-file goal, with documented responsibility
exceptions and below-300 splits when they reduce cognitive load.

## Acceptance Notes

- Canonical policy defines entry grant, included work, phase records, stop
  conditions, expiry, and authority limits.
- Accepted ADR captures the policy decision.
- AT-TDD, collaboration, quality, DoD, routing, readiness, and agent contract
  documents agree on the exception.
- The 300-line size goal and runtime review trigger align; the trigger does not
  require mechanical splits, and responsibility can justify splits below 300.
- Contract mirrors are checked for effective agreement; Claude skill mirror
  stays byte-identical.
- CI required-file and ADR number checks include the new canonical policy and
  ADR.
- No application behavior or test suite changes are in scope.

## Dependencies

- Parent: none
- Depends on: none
- Blocks: none
- Related: LISS-0017, LISS-0027, LISS-0029

## Adjudicator Decision Points

- Initial bounded policy request and scope approved by the Adjudicator on
  2026-12-11.
- ADR 0020 accepted by the Adjudicator on 2026-12-11.
- Adjudicator corrected the target to approximately 300 physical lines and
  explicitly requested responsibility-based splits below 300 when useful.
- The corrected policy diff, including the 300-line target and below-300 responsibility split rule, was accepted by the Adjudicator on 2026-12-11.
- Adjudicator authorized local commit, PR/CI, and merge to main on 2026-12-11.
- Delivery is in progress.
- No additional architecture or technology decision is included.

## Context

- Included: quickstart, human collaboration scheme, AT-TDD, source quality,
  definition of done, routing, readiness, agent mirrors, ADR controls, CI
  document checks.
- Omitted: application code, model/provider selection, test suite semantics,
  push/PR/merge, deletion or legacy retirement decisions.
- Assumptions: future adopters still provide one explicit human grant per
  refactor Issue; AI authorization is task-local and evidence-based.

## AI Planning Records

### AIP-0030-001

- Status: accepted
- Created by:
  - Agent/environment: Codex desktop, local repository checkout
  - Model as displayed: GPT-6 Luna (from user context)
  - Reasoning setting as displayed: N/A
  - N/A reason: not displayed in this execution context
- Created at: 2026-12-11
- Planning size: L
- Intended execution route: Architecture Path, host agent plus deterministic
  document checks and explicit Adjudicator contract review
- Intended scope: process policy and all effective agent contract surfaces;
  no product code
- Estimated token range: N/A
- Estimated token midpoint: N/A
- Token metric: N/A
- Estimation basis: not available in host context
- Assumptions: one human task grant delegates only the named Issue and phases
- Confidence: medium
- Revises: none
- Revision reason: none
- Superseded by: none

## References

- `docs/architecture/adr/0020-bounded-ai-refactor-approvals.md`
- `docs/collaboration/refactor-autonomy-policy.md`
- `docs/work-plans/WP-0003-refactor-autonomy-lane.md`
- `docs/collaboration/traces/2026-12-11-refactor-autonomy-lane.md`

## Work Notes

- 2026-12-11: user requested a template-level process change to reduce repeated
  gates for responsibility-based file splitting.

## Verification

- Awaiting explicit Adjudicator review of the completed contract/ADR diff.
- Static consistency and document checks are recorded in the Adjudicator review request `docs/collaboration/reviews/2026-12-11-refactor-autonomy-lane-adjudicator-review-request.md`.

## Process Review

- Outcome: not yet
- Lesson written: no
- Template-feedback path: none
