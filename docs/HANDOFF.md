# Agent handoff and historical record

For a new session, use [current status](CURRENT_STATUS.md), [AGENTS.md](../AGENTS.md), [getting started](GETTING_STARTED.md) and the task-relevant [maintenance guidance](REPOSITORY_KNOWLEDGE_LAYOUT.md#github-specific-maintenance-details). Current state lives in CURRENT_STATUS, not in a parallel handoff dashboard.

## Preserved handoff — 2026-11-01

The record below documents earlier checkpoints. Its candidate IDs, initial test counts and proposed next actions are historical; they do not supersede current agent routing or authorize resuming kernel expansion.

### Identities at that checkpoint

- Studio main after brownfield pilot merge: `184672588c8729c92793cd6e03ad71c2841af279` (prior to this documentation/greenfield branch).
- Research baseline: `SRS-FREEZE-2026-10-31-v1`, checkpoint `STUDIO-KNOWLEDGE-003R`; original bytes unchanged.
- Archive 003 re-verification receipt is at `checkpoint_intake/2026-11-01/STUDIO_003_REVERIFICATION.md`.
- 003R selector generalization: **NO-GO**. Canonical Studio kernel: partial, no host execution adapter. Product integration: NO-GO.

### Changes at that checkpoint

At that checkpoint, a default `UNIVERSAL_PROJECT_ASSESSMENT` structure was introduced for repository assessments. The later product-purpose correction made MODEL_ASSISTED_ENGINEERING the default for normal coding. Brownfield STUDIO-PILOT-001 recorded evidence checks, not product or release acceptance. Agent B ScanPlan began as an offline stdlib-only generator with 19 local passing tests and a traceable spec. This repository did not bind or modify Agent B's existing scanner code.

### Proposed actions at that checkpoint (superseded)

1. Re-run tests from [Getting Started](GETTING_STARTED.md) on an independent checkout. Record exact environment and outputs, including any CI account/billing blocker.
2. Produce reviewed canonical `studio_kernel` planning records for the ScanPlan spec, preserving unknown dimensions and stop rules.
3. Execute a single authorized, bounded verification action on a trusted host and import its independent signed receipt; until then kernel acceptance = HOLD.
4. Repeat without Studio for a controlled efficiency/defect comparison. Do not extend to network scanning or Stage 004.

Legacy `NEW_THREAD_HANDOFF.md` describes the 2026-10-31 archival state and must not be rewritten as a modern status document.


### Later product-purpose correction (historical record)

Read [PRODUCT_INTENT.md](PRODUCT_INTENT.md) first. Studio is not meant to *run* a development lifecycle or turn frontier coding models into workflow operators; it supplies trusted, task-appropriate software engineering/product knowledge so the model can **infer missing needs and make surgical build or maintenance changes for vibecoders**. Default coding mode is `MODEL_ASSISTED_ENGINEERING`, with normal tooling and proportional checks. A lengthy report, canonical kernel invocation or independent signature is not a prerequisite to routine engineering assistance. Formal workflows still apply when requested or justified by risk.

**Direction recorded at that checkpoint:** pause Studio feature and engine expansion. Keep the existing kernel and 715-record research. Review the [Boundary-informed adaptive repository knowledge layout](REPOSITORY_KNOWLEDGE_LAYOUT.md) and consolidate agent entry, current project truth, relevant SDLC and historical evidence **without moving code or rewriting research**. Boundary is a read-only case study; propose a careful migration before changing it. ScanPlan PR #8 was merged into Studio main as a scoped code-and-evidence change; its local evidence remains separate from product readiness.

### Bounded trial recorded at that checkpoint

[STUDIO-PILOT-002](../experiments/agent_b_scanplan/trials/STUDIO-PILOT-002/README.md) contains the first red→green ScanPlan validation change (23/23 local tests PASS) and reproducible exact file/log identities. It remains **INCOMPLETE** as a Studio kernel lifecycle trial: canonical reviewed planning, enforcing signing host, independent task-bound review and [comparison baseline](../experiments/agent_b_scanplan/trials/STUDIO-PILOT-002/COMPARISON_PROTOCOL.md) have not run. Do not promote a local builder test into a signed acceptance or production release claim.
