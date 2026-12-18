# Faithful Research Code

[English](README.md) | [简体中文](README.zh-CN.md)

A Codex skill for writing readable research scripts, checking scientific assumptions and reproducing published results. [SKILL.md](faithful-research-code/SKILL.md) defines the defaults.

## Everyday research

```text
$faithful-research-code Read the two Excel sheets, merge on firm and year,
and compute the annual means. Keep the intermediate tables easy to inspect.
```

- **Write in research order.** For data analysis, use a linear script like a Stata do-file. Keep meaningful intermediate variables and mark major steps with short Chinese comments unless another language is requested. Put simple calls such as `read_excel`, `merge` and `rename` on one line when readable. Skip automatic wrapping at 79 or 88 characters.
- **Keep the change local.** Inline one-off operations. Use functions for real reuse or complex algorithms, loops for repeated trials, and modules where a model or pipeline needs them. Respect the existing project structure.
- **Fail fast.** Let clear errors propagate. Disable implicit retries for scientific requests. Do not silently drop samples, change the device, switch models or invent defaults. Keep authentication, access controls, data protection and resource limits intact.
- **Check what can silently go wrong.** A merge can run successfully while duplicating observations. Check key uniqueness when the study requires it. Preserve split isolation, formulas and aggregation denominators. Ask about a missing scientific decision only when it affects the work.

## Running an experiment

When execution is authorized, run a short, inexpensive experiment directly. For a costly or long run, prefer one end-to-end trial with a small representative subset of real data when feasible. Keep trial outputs separate and proceed with the full protocol after a successful trial.

Use actual output and relevant existing checks. Skip speculative edge cases, mock datasets, injected faults and broad test suites unless requested or required by the protocol. On failure, diagnose the observed problem and verify the affected path. Stop when the task and relevant checks are complete. Report what ran and any limits on the conclusion.

## Supported Research Modes

- `EXACT_REPRODUCTION`: reproduce results from a specified source;
- `SPEC_IMPLEMENTATION`: implement a given equation, algorithm, or experimental protocol;
- `ADAPTATION`: make explicitly authorized changes while preserving declared components;
- `ABLATION`: change exactly one declared scientific factor;
- `AUDIT`: inspect existing code for deviations from the research method.

Ordinary web development, production-service refactoring, authentication security, and documentation-only edits should not trigger this Skill.

## Core Workflow

The task determines how much evidence to collect. A local edit or equation implementation does not require a new specification, a workflow diagram, a README rewrite or a monitoring service.

- For a complex new study that needs a durable record, reuse the existing specification or the [idea template](faithful-research-code/assets/research-idea-template.md). Preserve source decisions and link them to relevant code and checks.
- For a review, inspect the requested scope without editing unless authorized. Self-check by default. Independent agent review and re-review require an explicit request. See the [review guide](faithful-research-code/references/idea-and-review.md).
- For paper reproduction, formal comparisons, strict audits or release, use the applicable parts of the [research contract](faithful-research-code/references/code-generation-contract.md). Choose only the evidence needed for the claim.

### 1. Method and protocol

Resolve differences between the paper, supplement, reference implementation and user decisions before changing the affected method. Keep independent work moving.

### 2. Workflow evidence

For formal reproduction, map important inputs, transformations and selection rules to the actual code, outputs and checks. Explain relevant deviations. A diagram is optional.

### 3. Claim-to-Result Traceability

Every central claim, result table, and figure should map to:

```text
paper claim
  -> exact command
  -> frozen configuration
  -> data/model/evaluator versions and hashes
  -> seeds and run records
  -> raw outputs
  -> aggregation or plotting code
  -> expected result and tolerance
  -> actual execution status
```

Reported values must not be manually copied into tables or figures.

### 4. Tuning, Statistics, and Baseline Fairness

For formal comparisons, specify the applicable choices before evaluation.

- hyperparameter search space, method, and budget;
- validation/test access boundaries;
- checkpoint, threshold, and best-configuration selection rules;
- experimental unit, seeds, run count, and estimator;
- uncertainty, failed runs, and statistical denominator;
- differences in data, tuning budgets, compute, selection rules, and evaluators across baselines.

### 5. Reviewer-Ready Artifacts

For paper releases, public repositories, and artifact evaluation, the Skill also requires:

- frozen code and environment versions;
- separate smoke-test and full-reproduction commands;
- an executable command for every major claim;
- data/model provenance, licenses, and access restrictions;
- time, GPU/CPU, memory, storage, network, and external-service costs;
- release status for anonymous review and archival versions;
- known limitations and applicable ethics, privacy, or AI-use disclosures.

These release requirements are not imposed on an isolated equation or a small deterministic implementation.

## Install

### 0. Install Codex

Use a Codex surface that supports local Skills. For Codex CLI, install the current package with npm:

```bash
npm install -g @openai/codex
codex
```

Sign in when prompted. See the [official Codex quickstart](https://developers.openai.com/codex/quickstart/) for the desktop app, CLI, and IDE options.

### 1. Ask Codex to Install the Skill (Recommended)

Start a Codex task and send:

```text
Install the faithful-research-code skill from
https://github.com/Fangzhou-Code/faithful-research-code/tree/main/faithful-research-code
```

The installable directory is `faithful-research-code/`. The default local destination is `~/.codex/skills/faithful-research-code`. A copy installed on another host needs a separate update. Connecting remotely to the same host uses that host's installation.

### 2. Use the Built-In Skill Installer

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Fangzhou-Code/faithful-research-code \
  --path faithful-research-code
```

The installer downloads public repositories directly and falls back to Git sparse checkout when needed. It stops if `~/.codex/skills/faithful-research-code` already exists; back up or move the existing directory before reinstalling.

### 3. Install Manually with Git

```bash
git clone https://github.com/Fangzhou-Code/faithful-research-code.git
cp -R faithful-research-code/faithful-research-code ~/.codex/skills/
```

Start a new Codex turn and invoke the Skill explicitly:

```text
$faithful-research-code Implement the main experiment from the paper and supplement.
Do not introduce unauthorized semantic fallbacks.
```

## Usage Examples

### Paper Reproduction

```text
Use $faithful-research-code to reproduce the paper's main experiment, map every
reported result to its command and raw artifacts, and expose unresolved source
conflicts.
```

### Ablation Study

```text
Use $faithful-research-code to remove only the auxiliary loss, keep every other
scientific factor fixed, and document main and ablation experiments separately.
```

### Code Audit

```text
Use $faithful-research-code to audit this training pipeline for sample dropping,
clipping, checkpoint fallback, backend switching, and denominator changes.
Do not edit unless requested.
```

## Project documentation

Update the project's README when usage changes, the user requests it or the task calls for formal delivery. For a small change, edit only the affected instructions. The [research README template](faithful-research-code/assets/research-readme-template.md) covers full releases, including separate main and ablation commands, parameter roles, result provenance and verification status. Keep claims grounded in actual code and evidence.

## Python Semantic Fallback Auditor

Run this optional check for a targeted semantic audit or relevant reproduction and release work. Routine Python edits do not trigger a scan. Check the impact of each finding before changing code. Use `--min-severity low` for an exhaustive review.

Rules cover implicit SDK retries (RF504), retry configuration (RF505), concurrency (RF601), exceptions returned as values (RF602), quantile methods (RF701), and thread initialization order (RF702). Retry rule RF501 is high severity. Import aliases and local bindings are tracked by scope, so function-local imports and parameters do not overwrite outer bindings. Function-body imports are not treated as already executed module imports; unresolved execution order requires review. This is not cross-module data-flow analysis. Missing inputs and empty scans return an error.

For NumPy quantile and percentile functions, RF701 recognizes `method=` or the sixth positional argument; the fifth argument is `overwrite_input`. Dynamic argument unpacking requires review rather than being assumed to specify the estimator.

The repository includes a supplementary Python auditor:

```bash
python faithful-research-code/scripts/audit_semantic_fallbacks.py \
  path/to/changed_code \
  --min-severity medium --fail-on medium
```

Generate a JSON audit trail:

```bash
python faithful-research-code/scripts/audit_semantic_fallbacks.py \
  path/to/changed_code \
  --json
```

Source-authorized operations may use a reasoned suppression marker:

```python
# research-fidelity: allow=RF301 reason="Equation 4 requires clipping before reduction"
value = value.clip(-1, 1)
```

Suppressed findings remain in the JSON report. Inspect any relevant configuration or non-Python stages separately when they can change a result.

## Compact Output and Live Workflow

The guidance on reusing existing code draws on [Ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md). No extra plugin is required.

Use terminal output by default. Draw a diagram on request or when it clarifies a complex method. Start the viewer only for requested monitoring. For LLM usage, [connect actual request observations](faithful-research-code/references/usage-dashboard.md). Unobserved usage remains unknown.

### Dashboard Example

The optional viewer below uses simulated events and token counts. It shows main and ablation branches running concurrently. No model was called. Choose `--lang en` or `--lang zh-CN` for the interface.

![Optional workflow and token dashboard using simulated data](faithful-research-code/assets/dashboard-example.en.jpg)

Requires Python 3.11+. Adapt the [example plan](faithful-research-code/assets/progress-plan.example.json) to the actual project, then run:

```bash
python faithful-research-code/scripts/research_progress.py init runs/progress-001 --plan project-plan.json
python faithful-research-code/scripts/research_progress.py serve runs/progress-001 --lang en
```

Open the printed local URL. Use `event` at actual generation boundaries and `stage()` around actual scientific work. See [progress and output](faithful-research-code/references/progress-and-output.md) for integration and limitations. The scientific pipeline retains tracebacks and partial artifacts; the progress journal records only exception types. Chat Mermaid diagrams are snapshots. A hard kill can leave a last-known running state; the viewer never infers success.

The HTML page checks a lightweight status endpoint once per second. The graph and Token panel update at stage transitions or explicit batch/round progress events; request failures and changes in supervisor observation also trigger an update. Concurrent branches retain their own states. Successful per-request usage is still logged immediately and becomes visible at the next display boundary; a newly opened page shows the latest recorded state.

The persistent writer and viewer process newly appended events after initial reconstruction, using a request-ID index and incremental usage totals. They do not replay the entire history on every write or poll. Complete logs remain available for audit and independent reconstruction. An uncertain journal write retains the writer lock to prevent continuation across cache eviction or process restart; no automatic resend or log repair occurs.

Concurrent workers must use the serial collector started with `collect --endpoint <private-endpoint.json>` through `event --collector` or `stage(..., collector=...)`. The collector serializes journal writes, not science; it never retries events or cancels scientific processes. Predeclare conditional nodes with `condition`, and joins accepting skipped inputs with `optional_dependencies`. Use a frozen `total` and `update --completed N` for real work counts.

The auditor requires Python 3.11+ and accepts `--config resolved.json resolved.toml` to inspect configured retry/concurrency policies. Its JSON report explicitly lists unverified runtime/dynamic surfaces. Export YAML or executable configuration from the actual launcher rather than treating a static scan as complete verification.

## Repository Structure

```text
.
├── README.md
├── README.zh-CN.md
├── VALIDATION.zh-CN.md
└── faithful-research-code/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── assets/research-idea-template.md
    ├── assets/research-readme-template.md
    ├── assets/progress-plan.example.json
    ├── assets/execution-plan.example.json
    ├── assets/dashboard-example.en.jpg
    ├── assets/dashboard-example.zh-CN.jpg
    ├── assets/behavior-eval/
    ├── references/code-generation-contract.md
    ├── references/idea-and-review.md
    ├── references/progress-and-output.md
    ├── references/usage-dashboard.md
    ├── references/runtime-verification.md
    ├── scripts/audit_semantic_fallbacks.py
    ├── scripts/research_progress.py
    ├── scripts/run_research_workflow.py
    ├── scripts/evaluate_behavior.py
    └── tests/
```

The repository-level README files and optional validation record are not part of the installed Skill package.

## Validation

The following tools support development of the skill and specialized [runtime verification](faithful-research-code/references/runtime-verification.md). They are optional for everyday experiments.

- `scripts/run_research_workflow.py` optionally supervises an explicit local command DAG, including direct-child failure, timeout, cancellation, heartbeat, retained logs, and a completion manifest. Reuse an existing suitable scheduler instead of adding a second one.
- `scripts/evaluate_behavior.py` runs the same scientific behavior checks against separately generated candidates, retaining PASS/FAIL/TIMEOUT, code hashes, and logs. PASS requires all eight checks' completion evidence as well as exit code zero, including a correct published result; early exit and skipped checks fail. The frozen prompt/reference under `assets/behavior-eval/` tests the harness and supports repeatable comparisons; a reference rerun is not new cross-model evidence.

The evaluator saves candidate and test source snapshots before execution. It verifies the candidate snapshot hash and executes those source bytes directly with `compile`/`exec`, bypassing stale candidate bytecode. Reported hashes identify the saved snapshots even if the original source changes during evaluation. Imported helper modules and dependencies still require separate version pinning.

Executable local demonstration, with no scientific reproduction claim:

```bash
python faithful-research-code/scripts/run_research_workflow.py faithful-research-code/assets/execution-plan.example.json runs/local-example
python faithful-research-code/scripts/research_progress.py serve runs/local-example --lang en
```

The runner requires explicit `direct_children_only` scope. Nested multiprocessing, remote jobs, and detached daemons need their own appropriate supervisor. A failed run has no `RUN_COMPLETE.json` and its partial artifacts must not enter formal aggregation. A completion manifest establishes command execution, not scientific correctness.

Run the unit tests:

```bash
python3 -m unittest discover \
  -s faithful-research-code/tests \
  -p 'test_*.py'
```

The [validation record from 2026-09-20](VALIDATION.zh-CN.md) documents an earlier test run and simulated dashboard checks.

Trigger-fixture checks do not measure actual model activation accuracy or research-generation behavior; simulated usage and local tests do not establish live-service or paper-reproduction results.

## Limitations

- The auditor covers Python AST and explicitly supplied JSON/TOML, but cannot prove dynamic cross-module behavior or real outbound request counts;
- the Skill cannot replace author confirmation for an unspecified protocol;
- passing tests does not establish numerical reproduction of a paper;
- an author-run result cannot be described as an independent third-party reproduction;
- current venue policies govern anonymity, ethics, and artifact requirements.

## License

This repository does not currently include a license file. Default copyright rules apply until a license is selected.
