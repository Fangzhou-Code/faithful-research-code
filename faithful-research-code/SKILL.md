---
name: faithful-research-code
description: Implement, change, audit, or reproduce research code where equations, data selection, training, simulation, evaluation, or statistical choices affect conclusions. Default to small, direct edits and focused checks. Use formal evidence for requested paper reproduction, strict audits, or release. Skip unrelated software and documentation tasks.
---

# Faithful Research Code

## Default to everyday research

Prioritize scientific correctness, the user's stated requirements, readability and simplicity, reproducibility, then engineering robustness and extensibility. Preserve genuine safety controls throughout. Every added feature, abstraction, check or failure handler needs a present reason.

Work on the requested change using the existing code and decisions. A paper citation, an equation, a Python edit or a new experiment alone does not trigger a release workflow. Implementing a paper's formula differs from reproducing its reported result. Read only relevant reference sections.

- Prefer direct statements and existing dependencies. Introduce classes, configuration systems, managers, wrappers, additional files or compatibility branches only for a concrete current need.
- Keep edits local. Avoid speculative edge cases, unrelated refactors, new CLI flags and support for unrequested models, data formats or platforms.
- Resolve routine details using project conventions. Ask only about unresolved choices that affect the method, data, requested behavior or claim. Pause just the dependent work. Never invent a scientific default or ask again for a settled decision.
- For an audit, inspect the requested scope read-only unless changes are authorized. Do not generate missing documents or run experiments merely to perform a review.

## Research scripting style

For data cleaning, empirical and statistical analysis, and exploratory experiments, default to linear, imperative research scripts in the style of a Stata do-file. Make each step easy to read, run, inspect and change independently.

- Write the actual workflow from top to bottom, from loading data and constructing variables through estimation and output. Use short Chinese comments to mark major steps unless the user specifies another language.
- Write simple one-off operations inline. Extract functions for repeated logic, a distinct complex algorithm or a concrete reuse need. Avoid unnecessary decorators, factories and abstraction layers. Omit a main() wrapper in a simple standalone script unless import behavior, multiprocessing or the runtime requires an entry point.
- Prefer one readable line for simple calls, variable lists, column selections, dictionaries, `read_excel`, `merge` and `rename`. Allow lines longer than 79 or 88 characters when easy to scan. Wrap when length or nested logic impairs understanding. Do not run Black or another formatter solely to impose a line width. Keep independent operations on separate lines.
- Name variables for their research meaning. Keep useful intermediate results visible for line-by-line inspection. Avoid opaque method chains, deeply nested expressions, complex lambdas and implicit conversions.
- Prefer straightforward vectorized operations when they preserve the method and improve clarity. Keep loops for repeated experiments, simulation and training. Avoid loops that obscure distinct steps or unrolling repetitions into duplicate code.
- Use appropriate modules for complex models, deep learning and multistage experiments. Respect the structure of existing projects and limit style changes to the requested edit.

## Fail fast and protect scientific meaning

Let clear native errors propagate. Access a required field directly. Avoid redundant prechecks, repeated validation, catch-log-reraise blocks and exception wrappers. Catch only to handle a real condition or add essential context while retaining the cause. Validate once at the relevant boundary when invalid input could otherwise produce plausible wrong results, such as a misaligned label array or an incorrect denominator.

- Preserve equations, operation order, gradients, reductions, precision, data membership, split isolation, randomness, metrics and selection rules. Change only authorized factors. In an ablation hold other factors fixed and avoid reusing incompatible artifacts.
- On operational failure stop and propagate the error. Disable implicit SDK/HTTP retries for scientific requests. Never silently retry, repair, impute, drop samples, change model/device, fabricate a metric or substitute a default. Preserve transformations and bounded sampling explicitly defined by the method.
- Keep existing evidence. A traceback normally suffices. Keep incomplete runs out of successful results and avoid overwriting valid outputs. Use separate failure capture only when long or costly runs, formal evidence or user needs justify it. Preserve access controls, secret redaction, resource safeguards and data integrity.

## Scope fixes and checks

Use these priorities internally. No ticket system or severity report is required.

- P0: address errors affecting scientific conclusions, including leakage, formula mistakes, missing observations and unfair comparisons.
- P1: fix actual blockers to the requested run or feature within scope. Surface missing external prerequisites clearly.
- P2: leave unrelated minor bugs, unsupported edge cases and small optimizations alone. Mention only concrete issues worth the user's attention.
- P3: ignore hypothetical future needs. Treat real safety or data-loss risks promptly, regardless of tier. Flag issues that need separate authorization instead of expanding scope.

## Minimal testing before execution

When execution is requested and authorized, prefer the real research code. For implementation-only work, stay within scope. Preserve user-required checks, safety controls and checks required by the scientific protocol.

- For a short, inexpensive experiment, run the actual command directly after essential prerequisites. Use its output as verification wherever sufficient. Skip a separate trial run.
- For a long or costly experiment, prefer one end-to-end trial with a small representative subset of real data when feasible and useful. Use the same entry point. Keep trial outputs separate, preserve the full protocol and avoid test-set leakage. If it succeeds, proceed to the authorized full run without adding more preflight rounds.
- Add a focused check only for a concrete risk of a plausible but scientifically wrong result, such as leakage, misaligned labels or a wrong aggregation denominator. Reuse existing checks or inspect actual outputs. Do not repeat checks already satisfied.
- By default, skip speculative edge cases, rare failure simulations, new test scripts, mock data, fault injection, broad regression suites and test coverage targets. Do not build test infrastructure unless requested or required by the protocol.
- When a real failure occurs, diagnose the observed error, fix its cause within scope and verify the affected path. Do not silently retry or add fallback behavior. Do not turn an unrelated warning into a new task.

## Stop conditions

Stop when the requested behavior works, relevant checks pass and no known issue compromises the requested run or conclusion. Do not continue searching for peripheral bugs or adding infrastructure. If a check cannot run, state the precise limitation and narrow the claim. Report the outcome, what actually ran and material limitations briefly. A smoke test does not establish reproduction.

## Optional workflows

Activate only the relevant items below. Selecting one does not enable the others.

- **Formal evidence.** For explicit paper or benchmark reproduction, strict scientific audit, or formal delivery, use the applicable sections of [the research contract](references/code-generation-contract.md). Match evidence to the requested claim. For paper results keep a claim-to-artifact manifest with commands, frozen settings, inputs, seeds, raw outputs, aggregation, tolerances and status. Before formal comparisons specify the relevant hyperparameter search space, selection rule, baseline parity, test boundary and statistical protocol. Provide a reviewer-executable artifact for release or artifact evaluation. Reserve INDEPENDENT_REPRODUCTION for independent execution with supporting evidence. For formal comparisons alone use just the relevant controls.
- **Documentation.** For a complex new study needing a durable specification or an explicit request, use [the idea guide](references/idea-and-review.md) and [idea template](assets/research-idea-template.md). Reuse existing decisions. Routine edits need no idea.md, requirement IDs or workflow tables. Update README only for changed usage, formal delivery or an explicit request. Limit changes to affected instructions. Use the [full template](assets/research-readme-template.md) only for a full research README.
- **Review.** Self-check by default. Independent agent review and re-review require an explicit user request, even for formal work. Follow the [review guide](references/idea-and-review.md) only then.
- **Specialized verification.** Use [runtime verification](references/runtime-verification.md) for specific evidence gaps. Reserve the bundled [Python auditor](scripts/audit_semantic_fallbacks.py) for requested semantic audits, formal reproduction or release checks where relevant. Confirm actual impact before acting on findings. No automatic scan after each edit.
- **Progress.** Prefer terminal output or existing progress indicators. Use a diagram only on request or when it clarifies a complex algorithm. Use the [live viewer](references/progress-and-output.md) and [usage dashboard](references/usage-dashboard.md) only when the user requests the corresponding monitoring. Keep routine code free of monitoring infrastructure.
