# Software Research Studio

Software Research Studio helps frontier coding models build, evaluate and maintain software when the user does not know every engineering question to ask. It supplies product and engineering context so the model can find important gaps, choose relevant practices and deliver the smallest useful change with its normal tools.

The repository contains reusable guidance, preserved research and an optional Python planning/evidence kernel. **Studio is experimental.** The kernel works within its documented scope; a trusted execution host, complete lifecycle integration and measured improvement over ordinary model-assisted development remain unproven. See [current status](docs/CURRENT_STATUS.md) for verified results and open limits.

## Use Studio with a coding agent

Give your agent access to this repository and the project you want to work on, then state the outcome and permitted actions. For example:

> Read Software Research Studio's AGENTS.md and product intent. Use the relevant guidance to fix the failing sign-in flow in my existing project. Inspect its current docs and code, identify important missing requirements, make the smallest coherent repair and run the relevant checks. Report the actual changes, results and unresolved limits.

Studio does not connect to a project, execute tools or grant permissions by itself. A normal build/fix/maintenance request uses **MODEL_ASSISTED_ENGINEERING**. A comprehensive assessment is available when explicitly requested; a full report or kernel run is not required for every edit.

| Your task | Start here |
|---|---|
| Build, fix or improve a project | [Getting started](docs/GETTING_STARTED.md) and [agent entrypoint](AGENTS.md) |
| Understand product scope and behavior | [Product intent](docs/PRODUCT_INTENT.md) |
| Request an audit or verify supplied work | [Intake and evidence expectations](docs/AGENT_INTAKE.md) |
| Maintain a GitHub repository | [Maintenance guidance and GitHub operating details](docs/REPOSITORY_KNOWLEDGE_LAYOUT.md#github-specific-maintenance-details) |
| Check what currently works and what is blocked | [Current status](docs/CURRENT_STATUS.md) |
| See what changed | [Development changelog](CHANGELOG.md) |

## Optional: run the kernel

The kernel validates canonical records, assembles reviewed plans, maintains SQLite history and verifies supplied signed evidence. It does not inspect arbitrary repositories or run their commands. Use it when formal planning/evidence adds value to the task.

```sh
git clone https://github.com/holeyfield33-art/software-research-studio.git
cd software-research-studio
```

Follow [the environment setup and runnable examples](docs/GETTING_STARTED.md#optional-python-kernel) to install the pinned dependencies in a virtual environment. Python **3.12** is the verified local environment. The [kernel guide](studio_kernel/README.md), [planning reference](studio_kernel/PLANNING.md) and [signed-evidence reference](studio_kernel/EVIDENCE.md) explain the commands and exit codes.

## What lives here

| Area | Purpose and boundary |
|---|---|
| `docs/`, `AGENTS.md` | Active user/agent guidance; `docs/CURRENT_STATUS.md` is the single current-state authority |
| `studio_kernel/` | Partial canonical kernel; planning and signed-evidence import are implemented, actual host enforcement is missing |
| `studio_contracts/` | Earlier contract prototype, retained for history and regression checks; its record dialect is superseded |
| `architecture/UNIVERSAL-ARCH-001/`, `system_design/UNIVERSAL-001/` | Design checkpoints and research mappings, not proof of a complete implemented product |
| `pilots/`, `experiments/agent_b_scanplan/` | Preserved scoped experiments; local sample tests do not establish complete Studio acceptance |
| `preserved_freezes/`, `original_checkpoints/`, `checkpoint_intake/` | Frozen research, original archives and verification receipts |

The Studio-born [ScanPlan sample](experiments/agent_b_scanplan/README.md) is historical. Ongoing ScanPlan development and its current status belong to its [independent repository](https://github.com/holeyfield33-art/ScanPlan). Evaluating a repository does not make it a linked Studio product.

## Verification and limits

Local checks on **2026-11-29**, Python **3.12.14**, passed **124 kernel/contract tests** and **23 preserved sample tests**. Recovered-freeze verification and exact research mapping also passed. Commands, the source revision and hosted-CI limitations are recorded in [current status](docs/CURRENT_STATUS.md#verification-checkpoint).

The 2026-10-31 freeze remains byte-identical: **715 records, including 601 relationships**. The 003R selector's novel-input generalization remains **NO-GO**. Signatures authenticate attestations; they do not establish the truth of execution without a trusted host and independent oracles. No productivity multiplier, production readiness or independent product qualification follows from local tests.

Root `FROZEN_STATE.json`, `VERIFY_FREEZE.py` and `NEW_THREAD_HANDOFF.md` describe the historical freeze. Use the active guides above for current work and [the recovered-freeze verifier](docs/GETTING_STARTED.md#verify-the-preserved-research) for archival checks. MOTHERSHIP and D-004 remain separate evidence domains.
