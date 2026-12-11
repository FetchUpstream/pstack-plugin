---
name: no-comments
description: "Review comments and suppressions in a supplied code change, remove redundant explanations, and address the code issues they reveal. Use for /no-comments."
disable-model-invocation: true
---

# No comments

Review comments in the files or diff the user specifies. If no scope is given and a repository is available, inspect the current diff against its base branch, including working-tree changes. Otherwise use the material supplied in the conversation and identify missing context.

## Review the comments

Read the surrounding code before deciding whether a comment is useful. Flag narration, commented-out code, repeated information, and explanations of avoidable surprises in code the project controls. Name the relevant symbol and describe a focused change that could make the behavior clearer.

Preserve license headers, public API contract documentation, and explanations of verified constraints imposed by external systems or protocols. Preserve an issue or specification reference when it explains a constraint that code cannot express. Trace unusual warnings and constraints through the available code and history before judging them. When the evidence is insufficient, retain the comment and report the uncertainty.

Inspect lint and type-check suppressions in scope. Identify the suppressed rule and the reason for the suppression. Flag correctness or safety suppressions for investigation. Keep a suppression until a verified fix makes it unnecessary.

If an independent reviewer is available and appropriate, ask for a separate review of the same scope, then inspect its findings and proposed changes yourself. State whether a separate review actually occurred.

## Apply accepted findings

If the user requested changes and the files are editable, remove comments whose redundancy is established. Fix the underlying code in scope when that is part of the request, keeping externally visible behavior intact. Use `architect` when the accepted fixes require a design decision, and `principle-fix-root-causes` when a comment identifies an underlying defect.

For a constraint stated only in a comment, propose a type, test, lint, or runtime check where feasible. Replace the comment only after verifying that the check enforces the constraint. If the needed fix is outside scope or execution is unavailable, keep the constraint and report what remains to verify.

For review-only requests or inaccessible files, provide specific proposed edits and verification steps without claiming they were applied.

## Report

Summarize the comments and suppressions reviewed, accepted removals, underlying fixes, retained constraints, and unresolved findings. Report tests or independent reviews only when they occurred.
