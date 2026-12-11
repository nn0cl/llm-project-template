# Adjudicator Review Request: Refactor-only AI approval lane

## Review Target

- Artifact: ADR 0020 and the refactor-only AI approval lane contract diff
- Current phase at review time: process-only; corrected policy diff accepted before delivery
- Requested approval: accept or request corrections to this concrete template policy change
- Approval type: architecture / agent operating contract
- Approved scope: enable task-local AI review and recording of the existing phase and implementation decisions for one human-authorized, behavior-preserving source-structure refactor; keep LISS granularity and correction units
- Implementation allowed: no additional policy or code edits are authorized by this review request
- Post-review required: yes; commit, push, PR, CI, and merge require separate authorization
- Issue / branch: LISS-0030 / `process/refactor-autonomy-lane`

## What Changed

- Added canonical `docs/collaboration/refactor-autonomy-policy.md`.
- Added ADR 0020 and amended ADR 0003/0019 to record the bounded exception.
- Updated AT-TDD, collaboration governance, quickstart/readiness, Definition of
  Done, runtime routing, source quality, model routing, delivery rules, and gap
  register.
- Updated AGENTS, CLAUDE, Copilot, Grok, Cursor rules and the adjudicator / same
  context review skills; synchronized `.claude/skills` with `.agents/skills`.
- Added a grant field to the adjudicator review template and updated CI's
  required-document, ADR-sequence, and ADR-trace checks.
- Updated the source-file goal to approximately 300 physical lines and made
  responsibility-based splits valid below that target when they reduce cognitive load.
- Added LISS-0030, WP-0003, and the trace for this process change.

## Why It Matters

Repeated human approvals at every phase slow down responsibility-based file
moves even when externally observable behavior is unchanged. The lane requires
one human grant per named task, retains Phase 0/Red/Green/Refactor/final
verification artifacts, and returns to human approval for behavior or API
changes, test weakening, code retirement, architecture/technology decisions,
unverifiable consumers, failed required review, or scope expansion. Push, PR,
merge, and code-retirement authority are not delegated.

The source-file goal is approximately 300 physical lines, not a hard limit.
Record responsibility-based exceptions. The 300-line runtime threshold is a
disposition trigger, not a mechanical split rule. Split below 300 when distinct
responsibilities can be separated to reduce cognitive load without needless
indirection. The current LISS granularity and correction units are preserved.

## Adjudicator Checklist

- [ ] The bounded task-local grant and expiry are clear.
- [ ] All existing phase and implementation decisions remain recorded; no phase is skipped.
- [ ] Stop conditions prevent behavior change, test weakening, unverified legacy removal, and scope expansion.
- [ ] The 300-line goal, runtime disposition trigger, and below-300 responsibility splits are clearly distinguished.
- [ ] Agent contracts and mirrors express the same effective exception.
- [ ] The CI references and traceability behavior are acceptable.
- [ ] No commit or external delivery is inferred from this approval.

## Decision

- [x] Approved
- [ ] Approved with comments
- [ ] Rejected
- Decision notes: Adjudicator accepted the corrected diff on 2026-12-11, including the approximately 300-line target and responsibility-based splits below 300. At that review point, no commit or external delivery had yet been authorized; a later message authorized commit, PR/CI, and merge.

## Verification Evidence

- Base commit: `6bdb8f09c081f9192036a533addfe666efe8ad8b`
- Worktree state: dirty, dedicated branch
- Static checks: passed on corrected pre-commit worktree (35 changed paths).
- Local template regression: 40/40 passed on the base SHA with dirty worktree; final all-blocking CI is tracked on PR #45.
- Same-context AI review: not claimed. `docs/collaboration/prompt-instruction-change-control.md` requires explicit Adjudicator review of contract changes, and `.agents/skills/same-context-review/SKILL.md` directs contract/ADR changes back to the Adjudicator.

## Changed Files

See the linked LISS-0030 work plan and current branch diff; no product source files are changed.

## Next Safe Action

The corrected diff was accepted by the Adjudicator. Subsequent delivery authorization is recorded in LISS-0030 and the work trace.
