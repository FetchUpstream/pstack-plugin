---
name: ketchup
description: "Catch the user up on changes in this chat since their previous message, and explain any decisions waiting on them. Use for /ketchup."
disable-model-invocation: true
---

# Ketchup

Catch the user up on what changed after the last message they wrote before asking for ketchup. Treat agent reports and notifications as updates, not user messages. Use the conversation and artifacts available in this session. If a necessary part of the conversation or an artifact is unavailable, say so instead of filling the gap.

Keep the catch-up read-only. When connected sources are available, check the current state of relevant PRs, jobs, or other changing facts before reporting them. Distinguish confirmed facts from reports and unknowns.

Write in plain language. Explain what changed for the user and whether each requested item is done, running, failed, or unverified. Include a bug found and fixed along the way when it matters. Leave out implementation details unless the user needs them to understand or act.

Start with a short sentence saying what decisions or steps await the user, or that none do. Then:

1. Summarize each requested item in one short bullet. Use existing screenshots or videos when they help explain a visible change. Add a small diagram only when it clarifies a relationship.
2. List every outstanding decision or step that requires the user, including any that arose earlier. For each, give the relevant link if available, what changes, evidence, risks, and your recommendation. For a choice, explain the benefit and cost of each option. Say when a needed fact is unknown.
3. Name any remaining work you can do yourself separately from user decisions.

Do not omit decisions to meet a word limit. Do not invent action items, visuals, links, or results. If nothing changed and nothing awaits the user, say so.
