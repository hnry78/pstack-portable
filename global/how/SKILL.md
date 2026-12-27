---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one read-only subagent (using your host's research/explore subagent tool) that explores and explains in one pass. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.

## Output language (中文输出约束)

- Respond to the user in natural, concise Chinese for all explanations, analyses, plans, summaries, and reports.
- Keep code identifiers, CLI commands, file paths, API names, skill names (e.g., `/poteto-mode`), and principle names (e.g., `principle-prove-it-works`) in English.
- On the first or key mention of a technical term, annotate it as `中文（English）`.
- For repository artifacts (commit messages, PR descriptions, code comments, and docs), follow the target repository's existing language.
