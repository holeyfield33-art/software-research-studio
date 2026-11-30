# Canonical kernel implementation scope

This component guide describes implemented behavior and remaining limits. [Studio current status](../docs/CURRENT_STATUS.md) owns current results and priorities; [the kernel README](README.md) and [getting started](../docs/GETTING_STARTED.md) provide commands. Engine feature expansion is paused.

## Implemented

- Direct structural validation against the canonical candidate schema; exact record/digest references, structured fact conflicts, source/edge registry membership and candidate/input invalidation.
- Reviewed planning from canonical profile/fact/requirement/review inputs, explicit risk declarations and dependency-ordered task proposals. The planner assembles supplied judgments; it does not establish automatic applicability or execution authority. See [PLANNING.md](PLANNING.md).
- Ed25519 receipt verification with operator-pinned keys, verified PASS/FAIL observation import, retained proof bundles and task-bound independent-review checks. Acceptance returns a gate proposal; release remains separately controlled. See [EVIDENCE.md](EVIDENCE.md).
- Byte-verified output artifacts, conservative gate/release evaluation, transactional SQLite history, hash-linked canonical events, stale-writer exclusion and replay-derived snapshots.

The current local kernel/contract suite has **124 passing tests** on Python **3.12.14**. It uses synthetic fixtures and host attestations. It checks signature/binding failures, corrupt artifacts, stale inputs, malformed records, missing evidence, concurrent writers, interrupted transactions and proof retention. It does not demonstrate real-project host enforcement or complete Studio lifecycle acceptance.

## Remaining limits

- No actual capability-enforcing/signing host, complete lifecycle runner or independently executed end-to-end lifecycle trial.
- No reliable automatic applicability selector, calibrated autonomous risk policy, registered general domain validators, approval-exception or incident workflow.
- No complete task scheduling/replanning, cross-machine trust administration, independent external history anchors, schema migration/export tools or adversarial power-loss qualification.
- Candidate identity, declarations and environments are operator-supplied/attested; the kernel does not inspect arbitrary repositories or establish the truth of a signed statement by itself.

G3 acceptance remains pending broader semantic coverage and independent review. Frozen selector generalization and product integration remain NO-GO. The retained [ScanPlan sample](../experiments/agent_b_scanplan/README.md) is a local code-and-test experiment, not a completed kernel trial. The older descriptions of planning and authenticated evidence import as a future “next slice” are superseded by their implemented commands above; their real host integration remains open.

## Storage decision

A single local SQLite transaction file supplies atomic multi-record writes and replay. Exact canonical JSON blobs and events remain portable representations. This implementation decision does not prescribe SQLite for projects using Studio. It neither makes the database immune to a privileged rewrite nor establishes crash recovery under every filesystem failure.
