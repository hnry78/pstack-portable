---
name: principle-make-operations-idempotent
description: "Apply when designing commands, lifecycle steps, or processing loops that run amid crashes, restarts, and retries. Converge to the same end state regardless of partial prior runs."
disable-model-invocation: true
---

# Make Operations Idempotent

Design every state-changing operation to converge to the correct state however many times it runs and wherever the previous run stopped.

Derive each step from the state that exists, not from what the previous run meant to do. Read the current state, compare it to the goal, and apply only the difference.

Anything a run leaves behind (a lock, a temporary file, a half-written record, a claimed job) must be recognizable as stale by the next run, by evidence that holds wherever the previous run could have stopped. Write to a temporary path and rename it into place.

The test: what happens if this runs twice? What if the previous run crashed at every possible point? If the answer depends on what was left behind, add a reconciliation step.

## Output language (中文输出约束)

- Respond to the user in natural, concise Chinese for all explanations, analyses, plans, summaries, and reports.
- Keep code identifiers, CLI commands, file paths, API names, skill names (e.g., `/poteto-mode`), and principle names (e.g., `principle-prove-it-works`) in English.
- On the first or key mention of a technical term, annotate it as `中文（English）`.
- For repository artifacts (commit messages, PR descriptions, code comments, and docs), follow the target repository's existing language.
