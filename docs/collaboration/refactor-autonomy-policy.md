# Refactor-Only AI Approval Lane

This policy permits AI agents to approve and complete a narrowly authorized
source-structure refactor without stopping for a human at every phase gate. It
applies only to the named task and expires when that task is completed, closed,
or invalidated.

## Entry grant

A human Adjudicator must explicitly authorize the refactor task before work
starts. Record the grant in its local Issue and work plan (or equivalent
planning record), including:

- Issue ID and branch.
- named files/modules or a bounded inventory rule.
- the responsibility-separation goal and the approximate 300 physical-line
  target per source file.
- explicit exclusions, expected consumers, verification suites, and expiry.
- permission for the AI agent to review and record each listed phase decision.

The Issue and work plan must retain the grant, its expiry, each AI-delegated
phase decision, and final status. The human grant is not a blanket approval for
other issues, later tasks, commits, pushes, pull requests, merges, architecture
choices, or technology choices.

Keep the existing LISS granularity and reviewable change units. Every issue,
phase, correction, and material scope amendment still needs its own artifact
and must fit the grant.

## What qualifies

The task must preserve externally observable behavior and public contracts.
It may move existing declarations and logic, extract cohesive modules, clarify
ownership, and make import changes required to preserve the same resolved
consumer behavior. It may add characterization or structural tests when the
accepted Phase 0 design requires them. It must not change accepted assertions
or weaken test or verification coverage. Removing an emptied source file as
the direct result of an approved move is allowed; removing existing logic or
retiring a feature is not.

Aim for roughly 300 physical lines per source file, counting the complete
implementation behind facades and including private, legacy, and helper files.
This is a review goal, not a hard limit. A cohesive file may exceed it when a
split would add indirection or make one responsibility harder to understand;
record the measured size, responsibility, and reason. The existing 300-line
structure-review threshold triggers a disposition review but does not require a
mechanical split. Independently of size, split a file below 300 lines when it
contains distinct responsibilities and the separation reduces cognitive load
without creating vague helpers or needless indirection. Do not split a small,
cohesive responsibility just to increase the file count.

## Required phases and AI decisions

The grant delegates phase and implementation decisions; it does not remove phases or records.
For each task, the AI must perform and record:

1. **Phase 0**: inventory responsibilities, consumers (including private
   imports and dynamic entry points), baseline behavior, line counts, scope,
   exclusions, and blocking verification. Review and accept the bounded
   refactor specification before Phase 1.
2. **Phase 1 Red**: create only the approved characterization/structural tests
   and test-only support. Review the tests, expected Red/pass state, and
   coverage preservation before accepting them.
3. **Phase 2 Green**: implement the approved file moves and responsibility
   boundaries without behavior changes. Do not edit accepted tests to pass.
4. **Phase 3 Refactor**: review cohesion, names, imports, facade indirection,
   source-size dispositions, actual consumer compatibility, and unchanged
   behavior. Run focused, consumer-smoke, adjacent-regression, and all-blocking
   checks according to `verification-policy.md`.
5. **Final verification**: record the exact commit SHA, environment, test
   results, remaining files above target, and unresolved risks. Re-run all
   blocking suites after the final commit.

At each gate, the AI records the decision, reviewed artifacts, evidence,
findings and dispositions, and next authorized phase. The Issue and trace must
label these as `AI-delegated approvals`, not human Adjudicator approvals, and
record the original grant that authorizes them. An agent review uses the
effective route from `runtime-routing.md`; same-context review must switch to
reviewer role and use repository artifacts as evidence. A failed or unavailable
required review is not an approval.

## Mandatory stop and return to human approval

Stop the autonomous lane before making the out-of-scope change when any of
these occurs:

- behavior, output, error semantics, ordering, compatibility, or a public API
  would change or cannot be shown to remain equivalent;
- a test assertion, fixture, exclusion, or blocking suite must be weakened or
  removed;
- a legacy/deprecated implementation would be removed or declared unnecessary;
- a new architecture boundary, dependency direction, technology, provider,
  schema, or ADR decision is needed;
- consumers, dynamic loading, or compatibility obligations cannot be
  inventoried sufficiently;
- a failure is unexplained, evidence conflicts, or required verification or
  review is unavailable;
- work would exceed the approved files, Issue, correction unit, or task grant.

Record the finding and safe next action. Resume only after a human grants a
bounded scope amendment or moves the work to the ordinary approval process.
A discovered defect becomes a separate Issue unless an explicit human-approved
scope amendment authorizes it. Never silently repair it inside a refactor.

## Authority limits

The delegated authority ends at the task boundary. It does not authorize the AI
to grant itself a new scope, accept a new architecture/technology decision,
waive a required phase, remove existing logic, retire a feature, or perform
external delivery. Human approval remains required for the initial grant, policy/ADR changes, scope
amendments, and any stop condition above. CI and AI review evidence do not
replace this human authority.
