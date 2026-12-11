---
name: principle-build-the-lever
description: "Apply to non-trivial edits, migrations, analyses, and checks. Build a codemod, script, generator, or check that someone can rerun to do the work or verify it."
disable-model-invocation: true
---

# Build the Lever

When the work isn't trivial, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand. The bar is triviality, not repetition. Skip the tool only for a couple of obvious edits.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- For parallel work, use one shared recipe and verification check so each attempt follows the same rules.
- When you can write and run the tool, include it with the work if reviewers need it. If execution is unavailable, give the user a rerunnable check and state which results are still unverified.
- Build the smallest script that does or proves the job, never a framework.
