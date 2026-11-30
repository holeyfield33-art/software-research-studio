# Getting started with Software Research Studio

Studio provides engineering context to a coding agent using its existing tools. Read [product intent](PRODUCT_INTENT.md), [AGENTS.md](../AGENTS.md) and [current status](CURRENT_STATUS.md). Python is needed only for the optional kernel and local examples.

## Choose the task

| Request | Mode and expected result |
|---|---|
| Build, maintain, debug or improve | MODEL_ASSISTED_ENGINEERING: working change, relevant inferred needs and proportional verification |
| Explicit comprehensive repository audit | UNIVERSAL_PROJECT_ASSESSMENT: scoped findings and actionable priorities using the intake report structure |
| Verify an implementation | IMPLEMENTATION_VERIFICATION: exact candidate, commands, observed results and limitations |
| Review a design | DESIGN_REVIEW: evidence-linked design findings and disposition |
| Review a research checkpoint | RESEARCH_CHECKPOINT_REVIEW: identities, hashes, deltas and a separate accept/hold decision |
| Explicit architecture crosswalk | CROSS_PROJECT_MAPPING: advisory mapping |

For ordinary coding, state the desired outcome, project location and permitted actions. The agent should inspect enough context, select relevant guidance, make the smallest effective change and verify it. A full assessment, canonical record packet or signed receipt is not a prerequisite to every edit. See [the intake contract](AGENT_INTAKE.md) for consequential claims and explicit reviews.

## Maintain an existing repository

Start with the project's README, AGENTS, single current-status authority and relevant engineering guide. Use [repository maintenance and GitHub details](REPOSITORY_KNOWLEDGE_LAYOUT.md#github-specific-maintenance-details) for scoped PRs, dependencies, CI, security response, packaging and handoff. Select checks that fit the change and retain actual before/after evidence. An assessment target remains a temporary subject; it does not become a Studio dependency or product association.

## Optional Python kernel

Run from this repository root. The kernel declares Python 3.10+; the current local verification uses **Python 3.12.14**. Create a virtual environment before installing the pinned dependencies.

Linux/macOS:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r studio_kernel/requirements.txt
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r studio_kernel/requirements.txt
```

If activation is unavailable, invoke `.venv/bin/python` or `.venv\Scripts\python.exe` directly in place of `python`. The Windows commands describe setup; Windows execution was not verified in the current local checkpoint.

```sh
python -m unittest studio_kernel.test_receipts studio_kernel.test_planning studio_kernel.test_kernel studio_contracts.test_validate
python -m studio_kernel --help
```

The **124-test** suite checks the implemented kernel and retained prototype with synthetic fixtures. It is not evidence that your project's checks or a complete Studio lifecycle ran.

### Create a synthetic plan

```sh
python -m studio_kernel plan studio_kernel/planning_examples/cli.intake.json --output ../studio-cli-example-plan
```

Use a new directory name each run; the output directory must not already exist. It receives `plan.json` and `records.json`. A COMPLETE plan still has execution authority **UNKNOWN** and release **HOLD**. Real inputs must satisfy the [planning contract](../studio_kernel/PLANNING.md); [signed evidence](../studio_kernel/EVIDENCE.md) requires operator-owned trust configuration and actual attestations. Planning does not execute tasks.

### Verify the preserved research

```sh
python checkpoint_intake/2026-10-31/VERIFY_RECOVERED_FREEZE.py
python system_design/UNIVERSAL-001/build_research_mapping.py --check
```

These check the recovered freeze, its extracted bytes and the exact frozen research mapping. They do not rerun the selector or establish its reliability. Root `VERIFY_FREEZE.py` belongs to the original archive layout; it is not the active repository-root verification command.

## Optional preserved sample

From the repository root, with Python 3.11+:

```sh
cd experiments/agent_b_scanplan
python -m unittest discover -s tests -v
python -m scanplan plan examples/demo.json --output ../../../scanplan-studio-example.json
python -m json.tool ../../../scanplan-studio-example.json
```

Use a fresh output filename. The **23-test** historical sample creates deterministic test proposals, including positive/negative controls, independent-oracle requirements and NOT_RUN/HOLD fields. It does not scan websites or execute proposed tests. See [sample instructions](../experiments/agent_b_scanplan/README.md) and [preserved evidence](../experiments/agent_b_scanplan/EVIDENCE.md). Ongoing development belongs to ScanPlan's independent repository.

## Read results honestly

Identify the exact candidate and environment for consequential verification claims. Preserve PASS, FAIL, NOT_RUN, INCOMPLETE and UNKNOWN separately; a hosted job with no executed steps provides no application-test result. Report working changes first and explain material gaps. Studio's effect on engineering quality or productivity remains unmeasured; the examples do not establish a performance multiplier.
