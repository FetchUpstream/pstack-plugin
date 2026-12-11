---
name: show-me-your-work
description: "Keep a reviewable record of decisions and evidence during long or multi-phase work. Use for /show-me-your-work or when a user needs to review the reasoning and results of a run."
disable-model-invocation: true
---

# Show me your work

Keep one decision log for the work. Record meaningful choices, verification checkpoints, pivots, reversions, and blockers. Skip routine actions. For repeated iterations, record each iteration's outcome.

Use a table in the conversation, or a single file when the user requests an artifact or the available workspace supports one. Each entry contains:

| Field | Meaning |
| --- | --- |
| Time | The time of the decision, if known. |
| Phase | The workstream or stage. |
| Decision | What was chosen or done. |
| Why | The reason in plain language. |
| Evidence | A link or precise pointer to the supporting source or artifact. |
| Result | The observed outcome, or its current status. |

Write entries as the work happens when possible. Add a new entry to correct or supersede an earlier one, preserving the earlier decision and its history. Use evidence that is available in the session. Mark missing evidence and unknown times as unknown.

Before handing back the log, compare it with the available conversation and artifacts. Check that each entry describes an actual decision and that its evidence supports the claim. Add missing consequential pivots and corrections. Distinguish verified results from reports and untested assumptions.

Call attention to weak evidence, skipped checks, consequential risks, and gaps a reviewer should know about. If an independent review is available and appropriate, include its findings and identify the reviewer. Do not claim a review, tool run, or artifact that did not happen.
