---
name: no-prose
description: "Audit agent-facing instructions, replace enforceable rules with checks, and evaluate the remaining prose. Use for /no-prose."
disable-model-invocation: true
---

# No prose

Audit the agent-facing instructions in the scope the user provides. Use the available repository, files, or excerpts. If the scope is unspecified, use the accessible repository root. State any parts of the scope you cannot inspect.

## Inventory and classify

List the instruction files in scope and classify each claim as a restatement of an existing check, mechanically enforceable, or requiring judgment. Inspect the code and checks before concluding that a rule is already enforced. For a multi-file audit, record the sizes of the inspected files before and after any changes.

## Enforce and prune

Use `principle-encode-lessons-in-structure` to identify the smallest suitable type, API, lint, or test for each enforceable claim. When changes are requested and execution is available, add the check and verify that it fails on a real violation before deleting the prose it replaces. Remove a restatement only after verifying the existing enforcement.

Keep operational, security, and policy rules until actual enforcement has been inspected and verified. Keep judgment-based guidance where it will be available for the relevant task. Do not remove a rule on the strength of an unimplemented proposal.

When the user asks only for an audit, report proposed changes and evidence without editing files. If you cannot run the checks, report the proposed enforcement and a concrete way to verify it. Mark the prose as retained.

## Evaluate surviving instructions

If an evaluation is warranted and the necessary execution and independent grading are available, compare the current instructions with smaller sets on representative tasks.

1. Before running, specify the tasks, objective probes, scoring rubric, exclusion rules, and threshold for retaining extra instructions.
2. Run fresh, isolated repetitions for each condition under the same tasks and model settings. Include the full instructions, domain-only instructions, and minimal root instructions where those conditions are meaningful.
3. Check run records for which instructions each run actually used and for cross-condition contamination. Report missing records and deviations.
4. Grade artifacts with deterministic checks first. For subjective criteria, use a blinded independent review when available and counterbalance presentation order. Report replicate scores, spread, and probe pass rates.
5. Apply the stated threshold only to valid evidence. Investigate recurring failures and encode them in a check where practical.

If an evaluation cannot run, state which evidence is missing and give the user a concrete evaluation design. Do not present a proposed comparison as a completed experiment or prune surviving guidance based on assumed results.

## Report

Summarize inspected files, verified enforcement, changes or proposals, retained rules, and unresolved questions. For a completed evaluation, include the conditions, results, limitations, and the resulting decision. Keep the report proportional to the scope.
