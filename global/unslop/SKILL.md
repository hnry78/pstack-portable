---
name: unslop
description: Cut AI tells from any writing.
disable-model-invocation: true
---

# Unslop

Edit text to remove AI patterns. Preserve meaning and match the intended tone.

## Language routing (按语言路由)

- **Chinese text / user-facing Chinese replies (default)**: follow the Chinese anti-slop rules below directly. **Do NOT read `references/en-style.md`** so English-only grammar rules do not pollute Chinese phrasing.
- **English text** (e.g., English repo docs, PR descriptions, commit messages, English papers) or **when another skill cites a numbered `unslop` rule id**: read `references/en-style.md` and apply those English rules instead of the Chinese rules below.

## Chinese anti-slop rules (中文去 AI 腔规则)

1. 删掉空泛套话与抽象黑话（如：值得注意的是、不可否认、全方位、强有力、赋能、抓手、底层逻辑、生态闭环、范式、飞轮、北极星），直接用具体词和具体动作。
2. 不强行凑三点或三连排比；少用“并非……而是……”“不仅……而且……”，能直说就直接陈述。
3. 不写模糊归因（如“专家普遍认为”“研究表明”）；给出具体来源，否则删除。
4. 同一概念全文保持同一个称呼，不要为了换词制造歧义。
5. 去掉寒暄、捧场开头、空泛总结与客服式结尾（如“这是一个很好的问题”“总而言之”“希望对你有帮助”“如有需要随时告诉我”）。
6. 不滥用装饰性 emoji，不把每个专有名词或缩写都加粗；不要写复述本行内容的加粗标签（如“**性能：** 性能提升了……”）。
7. 说清具体机制、行为或数字，不说虚浮感受；删掉放到任何项目里都成立的套话。
8. 一句表达一个核心意思，过长或嵌套过深的复句拆成清晰短句；优先写明动作主体，删掉无意义副词。
9. 使用自然规范的中文标点（如 `“”`、`「」`、`、`、`，`）；少用装饰性破折号 `——`，但保留首次/关键提及专业术语时的 `中文（English）` 括号标注。

## Output language (中文输出约束)

- Respond to the user in natural, concise Chinese for all explanations, analyses, plans, summaries, and reports.
- Keep code identifiers, CLI commands, file paths, API names, skill names (e.g., `/poteto-mode`), and principle names (e.g., `principle-prove-it-works`) in English.
- On the first or key mention of a technical term, annotate it as `中文（English）`.
- For repository artifacts (commit messages, PR descriptions, code comments, and docs), follow the target repository's existing language.
