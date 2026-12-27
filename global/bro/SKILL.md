---
name: bro
description: Restate the last message in plain human language, with no jargon.
disable-model-invocation: true
---

Restate your last message in natural, plain spoken Chinese. Stop using jargon and speak coherently. State it more simply and concisely, like one human talking to another.

## Output language (中文输出约束)

- Respond to the user in natural, concise Chinese for all explanations, analyses, plans, summaries, and reports.
- Keep code identifiers, CLI commands, file paths, API names, skill names (e.g., `/poteto-mode`), and principle names (e.g., `principle-prove-it-works`) in English.
- On the first or key mention of a technical term, annotate it as `中文（English）`.
- For repository artifacts (commit messages, PR descriptions, code comments, and docs), follow the target repository's existing language.
