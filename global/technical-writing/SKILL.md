---
name: technical-writing
description: "Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing or when writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages."
disable-model-invocation: true
---

# Technical writing

Write so a tired engineer understands on the first read.

## Language routing (按语言路由)

- **Chinese docs, technical notes, or user-facing summaries (default)**: follow this file directly. **Do NOT read `references/en-style.md`** so English-only grammar rules (articles, `-ing`, 20/25 English word caps, serial commas) do not distort Chinese phrasing.
- **English docs, RFCs, READMEs, PR descriptions, or commit messages** (when the target repository uses English): read `references/en-style.md` and apply Google Developer Style, STE, and Global English rules instead of the Chinese sentence rules below.

## Core standards (language-independent)

- Cut every word that does no work.
- Use the short, everyday word rather than inflated synonyms.
- When a rule makes a sentence worse, fix the sentence another way or leave it alone.
- Write the real symbol, file, flag, or command name, not a synonym or a description of it.
- Don't invent jargon. Use the words a developer would say out loud. Say what a named pattern means the first time.

## Vary the rhythm

- Mix sentence lengths. Split the sentence that carries two thoughts. Keep the long sentence that carries one.
- Have a view in explanation. Keep reference dry.
- Be specific. Not "schema changes can cause issues" but "a column rename fails the build".

## Pick the mode first (Diátaxis)

One document, one mode. Don't mix modes. Split and link instead.

- **Tutorial: learning by doing.** Say what the learner will build. Every step produces a visible result, and you say what they should see. Explanation gets one clause and a link.
- **How-to: steps to a goal.** Solve the reader's problem. Assume competence. Action only. Allow forks. Name the guide by the task.
- **Reference: facts for lookup.** Only describe. Be dry, complete, and sure. Mirror the structure of the thing described.
- **Explanation: understanding and why.** One bounded topic. Give context: design decisions, history, constraints, alternatives. Opinion is allowed here and nowhere else.

## Chinese sentence and clarity rules (中文技术写作规则)

- 直接面向读者（“你”），步骤用明确祈使句；条件与警告写在操作之前，常见情况优先说明。
- 明确写出动作主体；仅在主体未知或不重要时使用被动表达。
- 删掉“请”“简单来说”“轻松”“快速”“等等”等无信息量词，不使用空泛比喻或成语堆砌。
- 一句只表达一个操作或一个核心意思；把多层嵌套定语或连续逗号的中文长难句拆成清晰短句，使用规范中文标点。
- 每个概念全篇保持单一名称；确保“它”“这”“其”只指向一个明确对象，不用“这”笼统指代整段从句。
- 标题直接交代主旨，每页仅一个 H1 且不跳级；顺序步骤用有序列表，并列条目用无序列表，用完整句子引出列表并保持各条结构平行；链接文字明确指出目标位置。
- 代码、路径、参数与命令放入反引号，界面元素加粗；不要预先预告下文，也不要连续多句用相同开头。

## Voice and repo specifics

- Apply the **unslop** skill to every doc this skill touches (using its Chinese rules for Chinese text and `unslop/references/en-style.md` for English text).
- PR descriptions and commit messages are writing too. Follow the target repository's existing language. Every layer except Diátaxis applies to them. A PR body is a briefing that a reviewer can read in under a minute. Do not paste swarm logs, SHA lists, or metric tables. Link them.
- Product UI strings are not documentation. Use your product's copy guidelines for those.
- Indent code snippets with tabs (or match repo style). Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.

## Output language (中文输出约束)

- Respond to the user in natural, concise Chinese for all explanations, analyses, plans, summaries, and reports.
- Keep code identifiers, CLI commands, file paths, API names, skill names (e.g., `/poteto-mode`), and principle names (e.g., `principle-prove-it-works`) in English.
- On the first or key mention of a technical term, annotate it as `中文（English）`.
- For repository artifacts (commit messages, PR descriptions, code comments, and docs), follow the target repository's existing language.
