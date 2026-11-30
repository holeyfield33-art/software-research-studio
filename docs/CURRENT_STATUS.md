# Studio current status

**Updated:** 2026-11-29. This is the single mutable current-state authority. [Getting started](GETTING_STARTED.md) describes use; [the changelog](../CHANGELOG.md) records development history. Product scope remains defined by [product intent](PRODUCT_INTENT.md).

Studio provides engineering guidance and an optional partial kernel. Engine feature expansion remains paused. Its effect on frontier-model engineering quality and productivity has not been measured in a controlled comparison.

## Implementation and research

| Area | Current state | Evidence boundary |
|---|---|---|
| Frozen 003/003R research | Archive integrity verified | 715 records, including 601 relationships; [003 re-verification receipt](../checkpoint_intake/2026-11-01/STUDIO_003_REVERIFICATION.md) remains a scoped historical result |
| 003R novel-input selector | **NO-GO** | Known rationale, contradiction, malformed-input and side-effect selection failures are not cleared by archive checks |
| Agent guidance | Available for build, evaluation and maintenance | MODEL_ASSISTED_ENGINEERING is the default for normal coding; comprehensive assessment is explicit |
| GitHub maintenance guidance | Integrated in [PR #14](https://github.com/holeyfield33-art/software-research-studio/pull/14) | [Existing guide](REPOSITORY_KNOWLEDGE_LAYOUT.md#github-specific-maintenance-details), not a daemon, runtime feature or proof that a repository has enabled every control |
| Canonical kernel | Partial implementation | Validation, reviewed planning, SQLite history, signed evidence import and acceptance proposals are implemented; [kernel limits](../studio_kernel/IMPLEMENTATION_STATUS.md) remain |
| Universal architecture | Design candidate | [UNIVERSAL-ARCH-001](../architecture/UNIVERSAL-ARCH-001/README.md); older UNIVERSAL-001 milestones are historical design sequencing |
| Trusted execution host and full lifecycle acceptance | Missing / NOT_RUN | No enforcing host integration or independent complete end-to-end trial |
| Brownfield pilot | Started / HOLD | [STUDIO-PILOT-001](../pilots/STUDIO-PILOT-001/README.md) demonstrated scoped evidence controls |
| Greenfield sample | Historical, with 23 local tests | [Studio copy](../experiments/agent_b_scanplan/README.md) preserves the 19-test initial and 23-test follow-up checkpoints; canonical acceptance remains HOLD |
| Product integration and production qualification | **NO-GO** | No independent qualification, complete lifecycle acceptance or production authorization established |

ScanPlan's ongoing application development and current test count belong to its independent repository. The retained Studio sample is not a second active application source. MOTHERSHIP and D-004 remain separate evidence domains.

## Verification checkpoint

Source baseline: `0a3a6a3b9056fef43da2b7b33c6b6d382bfcaa44` (main after maintenance-guidance merge). Documentation refreshes do not change executable code, dependencies, workflows or frozen evidence. Local checks below ran on **Linux, Python 3.12.14**, on 2026-11-29; the suites and command walkthroughs also passed in a fresh virtual environment with the pinned requirements.

| Check | Command from repository root unless stated | Observed result |
|---|---|---|
| Fresh environment | `python -m pip install -r studio_kernel/requirements.txt` inside a new virtual environment | **PASS**: jsonschema 4.26.0, rfc3339-validator 0.1.4, cryptography 50.0.1 |
| Kernel, planning, receipts and prototype | `python -m unittest studio_kernel.test_receipts studio_kernel.test_planning studio_kernel.test_kernel studio_contracts.test_validate` | **124/124 PASS** |
| Preserved ScanPlan sample | From `experiments/agent_b_scanplan`: `python -m unittest discover -s tests -v` | **23/23 PASS** |
| Recovered-freeze integrity | `python checkpoint_intake/2026-10-31/VERIFY_RECOVERED_FREEZE.py` | **PASS**: 175 inventory files, 177 extracted files byte-identical, 151 003R hashes, 8 nested ZIP CRC checks |
| Exact research mapping | `python system_design/UNIVERSAL-001/build_research_mapping.py --check` | **PASS**: frozen IDs, sources, relationship metadata and partition digests |
| User command walkthroughs | Kernel help, synthetic CLI plan and preserved ScanPlan demo from [getting started](GETTING_STARTED.md) | **PASS**: plan COMPLETE, authority UNKNOWN, release HOLD; sample proposal generated |
| Hosted baseline CI | [Main run 46357627173](https://github.com/holeyfield33-art/software-research-studio/actions/runs/46357627173), Linux/Windows jobs | GitHub conclusion failure; job metadata contains no executed steps. Application checks **NOT_RUN**; platform cause unconfirmed |

The local total is **147 tests**, not 147 project acceptance gates. Windows execution was not established by this Linux checkpoint. Hosted CI remains separate from local evidence; a job without executed steps is neither a passing suite nor proof of a failed application assertion.

## Current maintenance direction

1. Keep README, agent entry, current status and relevant engineering guidance consistent. The November 29 update adds the missing GitHub operating details within the existing maintenance section.
2. Use this guidance for authorized, bounded project changes; verify the actual target and keep outcomes candidate/environment-bound. Do not add Studio engine features merely to increase process coverage.
3. Retain open integration and comparison limits. A controlled efficacy claim or complete lifecycle claim needs its own real evidence; qualitative examples and signatures alone do not establish either.

Frozen checkpoints, original reports, negative findings and historical handoffs remain preserved. These priorities do not authorize new product links, Stage 004, autonomous scanners or deployment work.
