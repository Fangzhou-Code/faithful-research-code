# Minimal runtime verification

## Choose the smallest check that resolves the question

For ordinary runs follow [minimal testing](../SKILL.md#minimal-testing-before-execution). Confirm retry settings from the actual client configuration when relevant and propagate real errors. Skip separate simulated requests, fault servers, supervisors, run manifests and SDK pins by default. Use the auditor only for the scopes defined in the skill.

For an explicit client reliability test or an actual claim about transport behavior, verify the relevant cases with a local failing transport. Choose among 429, 500, timeout, connection failure and malformed response. Check one attempt, propagated error, no subsequent sample and no reportable output. A mocked function cannot prove SDK behavior.

For this targeted verification record effective settings, client version and observed attempts without secrets. If unavailable, identify the unverified claim without blocking independent work.

## Optional semantic audit

Run `python <skill-dir>/scripts/audit_semantic_fallbacks.py <relevant-path> --min-severity medium --fail-on medium` for a targeted audit when appropriate. Include low severity only for an exhaustive review. Treat matches as leads requiring evidence. Check relevant non-Python configuration when it affects the result. Do not change correct code merely to silence the scanner.

## Optional local command runner

Only use the runner for requested local supervision or a concrete verification need without an existing suitable tool. If selected, declare required_checks so completion reflects the intended checks. Never present a placeholder command or static scan as runtime evidence.

```bash
python <skill-dir>/scripts/run_research_workflow.py <execution-plan.json> <fresh-run-dir> --cwd <project-dir>
python <skill-dir>/scripts/research_progress.py serve <fresh-run-dir>
```

The [example plan](../assets/execution-plan.example.json) is runnable from any directory and demonstrates only local command execution, not a paper result. Replace it with actual commands and checks. Every node has an argument array, dependencies, and a finite `timeout_seconds`. `{python}` resolves to the runner's interpreter; all other arguments are literal. No shell parsing, implicit retries, resume, or command substitution. Only execution-track unconditional command nodes are supported. Expand conditions/loops explicitly before invoking this runner, or retain the project's existing protocol-aware runner.

`max_parallel` is frozen in the plan. Values above one require `parallelism_source`; this is a recorded scientific authorization, not an automatic inference from diagram layout. Required checks identify existing nodes. An empty list requires an explicit `no_runtime_checks_reason` and does not establish runtime verification.

The sole supervisor writes progress events, so its children do not write the same journal or use a collector. Each command receives `RESEARCH_RUN_DIR` and its own `RESEARCH_NODE_DIR`; stdout/stderr stay in `<node>/stage.log`. Commands must stage their outputs in the run directory. Only an existing `RUN_COMPLETE.json` makes this run eligible for further reviewed publication. This marker contains command exit codes and log hashes; it does not prove scientific correctness or publish a paper claim. Never aggregate partial outputs based merely on a file existing.

First observed nonzero exit, timeout, launch failure, or observer error stops new dispatch. The supervisor terminates active owned children, waits for their exit, preserves independent outcomes and logs, and re-raises the original failure. If termination cannot be confirmed, `termination_unknown` records the affected node in supervisor/failure metadata and the viewer displays unknown, including when the original stage already failed due to timeout. The original failed journal event remains intact; a failed stage does not prove that its process exited. No completion manifest is published for a failed run. Plan, logs, pending manifest, failure metadata and available events remain for inspection.

To keep this runner small and portable, plans must declare `process_scope: direct_children_only`: commands may use threads but must not spawn additional processes, daemons, remote jobs, or detached workers. Such methods require their existing process-tree-aware scheduler; do not silently disable source-defined multiprocessing to fit this runner. The capability boundary is explicit and validated before launch, not a promise to manage arbitrary process trees.

The supervisor updates an atomic heartbeat once per second. After five seconds without a heartbeat, the viewer labels observed running nodes unknown; it does not invent failed/succeeded events. If the supervisor is hard-killed, surviving direct children may finish staging outputs, but no supervisor completion marker exists and those outputs are not reportable. A finished preparation heartbeat without a completion marker is displayed as awaiting publication, never as verified success.

## Repeatable model-candidate evaluation

Use [the frozen behavior prompt](../assets/behavior-eval/prompt.md) in a fresh task for each model/configuration being evaluated. Give the model the skill and prompt, not the reference candidate. Save each generated module separately. Then run:

```bash
python <skill-dir>/scripts/evaluate_behavior.py <candidate.py> <fresh-evaluation-dir> --generator-id <actual-model-and-settings>
```

The bundled eight test methods exercise formula/domain checks, complete population accounting, four mock failure types, branch-order independence, paired generation RNGs, bootstrap isolation, observer failure before publication, and successful publication. The successful path checks the hand-computed result (5, numerator 30, denominator 6), returned-versus-published report equality, and completed progress. The supplied `reference_candidate.py` came from a previous local forward test and exists to verify that the evaluation harness itself works; rerunning it is not a new model evaluation.

PASS requires exit code zero **and** `checks.json` proving every required test method completed successfully, with the exact expected test names and count. Required names are read from the frozen test source. Early process exit, skipped/missing tests, missing completion evidence, incorrect final results, and missing publication cannot receive PASS. The receipt is test evidence, not a security boundary against a malicious candidate running in the same process.

The evaluator snapshots candidate and test source bytes before launch and retains those snapshots, their hashes, test output, failed runs, commands, and PASS/FAIL/TIMEOUT. It compiles the verified candidate snapshot directly instead of accepting an existing `.pyc`; hashes describe the evaluated snapshot even if the original file subsequently changes. The original candidate directory remains the working directory and local import location, and `__file__` remains the original candidate path. Imported helper modules and dependencies are not frozen by this single-module fixture; preserve their versions separately when applicable. `generator-id` is user-supplied provenance, not independently verified identity. Run all predeclared candidates and report the full denominator; do not retain only passing samples. The tool uses no model API and does not silently choose a model or incur model charges. Candidate modules are executable code and use the current host's execution permissions; this is not an untrusted-code sandbox.

This supplies a reusable comparison procedure, not a universal cross-model guarantee. Report only the model/candidate/scenario combinations actually executed. The separate `tests/behavior-cases.json` remains a prompt inventory, not measured automatic activation accuracy. A claim about selection accuracy requires real host/model invocations with recorded selection traces, including negative cases.
