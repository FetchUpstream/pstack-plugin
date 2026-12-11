---
name: reframe
description: "Find and explain expert terminology for what the user is building, connect it to neighboring fields, and rewrite their description using the useful terms. Use for /reframe."
disable-model-invocation: true
---

# Reframe

Teach the user the established terms for what they are building. Start with their description and any relevant files, code, or other sources available in this conversation.

If the description could refer to more than one problem, name two or three plausible interpretations. Give a term and a distinguishing sign for each, then explain which interpretation you use and why.

1. Give 8 to 12 useful terms, ordered by how much they affect what gets built. For each, explain its meaning in plain language, identify what it names in the user's description, and give a concrete question the user could ask an agent.
2. Connect each term to a real project, paper, or system that uses it in that sense. Prefer primary sources. Open each source and check that it supports the usage before linking it.
3. Identify two or three neighboring fields that address a similar problem. Explain what carries over, where each analogy stops, and which terms are useful here.
4. Name important considerations missing from the user's description, then rewrite that description using the terms that fit.

Use fewer terms or fields if the evidence does not support the full list. If a source cannot be checked, leave the citation out and say which usages remain unverified. Do not invent sources or force terminology onto the user's work.
