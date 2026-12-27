# 依赖关系与调用方式全量梳理（57 个入选 Skill）

## 一、核心结论：这 57 个 skill 都是哪种调用方式？

先给出精确核查结果：**57 个入选 skill 全部在 YAML frontmatter 中设置了 `disable-model-invocation: true`**（原版 60 个里唯一没设它的是 `setup-pstack`，已被我们跳过）。

对应你问的 4 种调用方式，分布如下：

| 调用方式 | 数量 / 说明 | 对应哪些 skill |
| --- | --- | --- |
| **① 自动调用**（模型看到用户意图自行触发） | **0 个** | 无！因为全部设了 `disable-model-invocation: true`（除非你自己删掉某个 skill 里的该字段） |
| **② 必须由用户显式 `/skill名` 调用** | **全部 57 个都支持显式触发；其中 21 个“基本只能靠你显式调用”**（没有任何其他工作流 skill 会自动拉它们） | `poteto-mode`、`poteto-help`、`in-your-own-words`、`sharpen`、`reframe`、`bro`、`teach`、`recall`、`blast-radius`、`no-prose`、`reflect`、`automate-me`、`create-verification-skill`、`maintain-verification-skill`、`create-formal-verification-skill`、`maintain-formal-verification-skill`、`statechart`、`correct`、`typescript-best-practices` 等（注：`poteto-help` 里会*推荐*你去敲它们，但不自动执行） |
| **③ 由其他 skill / playbook 调用**（你先启动入口 skill，它按步骤读下游 `SKILL.md`） | **36 个**（会被 `poteto-mode`、它的 22 个 playbook 或其他中层 skill 串联调用；这些也可以由你直接 `/skill名` 显式调用） | 典型如：`architect`、`arena`、`swarm`、`interrogate`、`figure-it-out`、`benchmark-checklist`、`tdd`、`how`、`why`、`unslop`、`technical-writing`、`ketchup`、`no-comments`、`show-me-your-work` 以及全部 **24 个 `principle-*`** |
| **④ 由 Agent 判断是否调用** | **仅在你先激活上层总控 skill 后才发生！** | 平时普通对话里 Agent **无权**主动触发任何一个；只有当你输入 `/poteto-mode`（或 `/figure-it-out`、`/teach`、`/no-comments` 等）后，Agent 才会按当前任务判断是否需要去读 `architect` / `arena` / `why` / 某条 `principle-*` 等下游 skill |

> **一句话记忆**：
> - **平时**：全是「**必须显式调用**」（省 token、不乱跑）。
> - **开了 `/poteto-mode` 后**：变成「**总控按 playbook 串联调用 + Agent 判断按需读叶子 `principle-*`**」。

---

## 二、核心依赖关系图（Mermaid）

```mermaid
flowchart TD
  subgraph Entry["顶层入口 (全局)"]
    PM["poteto-mode (22 playbooks)"]
    PH["poteto-help (索引/向导)"]
  end

  subgraph Mid["中层工作流 (全局)"]
    FIO["figure-it-out"]
    ARC["architect"]
    ARN["arena"]
    SWM["swarm"]
    INT["interrogate"]
    TCH["teach"]
    HOW["how"]
    WHY["why"]
    KT["ketchup"]
    BRO["bro"]
    TW["technical-writing"]
    UNS["unslop"]
    ATM["automate-me"]
    RCL["recall"]
    NOP["no-prose"]
    CVS["create-verification-skill"]
  end

  subgraph Proj["项目级按需 (project/)"]
    NC["no-comments"]
    SMYW["show-me-your-work"]
    CFV["create-formal-verification-skill"]
    MFV["maintain-formal-verification-skill"]
    SC["statechart"]
    MVS["maintain-verification-skill"]
    TS["typescript-best-practices"]
  end

  subgraph Agents["子代理角色 (agents/)"]
    PA["poteto-agent.md"]
    CS["comment-sicko.md"]
  end

  P["24 个 principle-* (全局叶子规则)"]

  PM --> PA
  PM --> FIO & ARC & ARN & SWM & INT & TDD["tdd"] & BC["benchmark-checklist"] & TW & UNS & WHY & KT
  PM -.->|"若项目已装"| NC & SMYW
  PM --> P

  FIO --> ARC & ARN & P
  FIO -.->|"若项目已装"| SMYW
  ARC -.->|"多方案对比时"| ARN
  INT --> ARN & IYOW["in-your-own-words"]
  ARN --> PM & P
  SWM --> PM
  TCH --> HOW & WHY & UNS
  KT --> BRO
  TW --> UNS
  ATM --> PM & UNS
  RCL --> PM & UNS & ATM
  NOP --> PM & P

  NC --> CS
  NC --> ARC & WHY & PM & P
  SMYW --> PM & UNS
  CFV --> SC & MFV
  MFV --> CFV
  CVS -.->|"配套维护"| MVS
  P -.->|"explain-the-number"| BC
  P -.->|"type-system-discipline"| TS
```

*(注：`poteto-help` 作为“活字典”引用几乎全部 skill 的相对路径，图中为保持清晰未画满放射线。)*

---

## 三、完整 57 个 Skill 依赖与调用方式总表

图例：
- **范围**：`全局` = `global/`，`项目` = `project/`
- **调用方式**：
  - `显式` = 只能（或主要）由你输入 `/skill名` 启动
  - `显式 + 被调用` = 既可你直接 `/skill名`，也会在启动上层 skill 后被其读取调用
  - `被调用为主` = 主要供 `poteto-mode` 等按需读取（你也可以手动 `/skill名` 触发）

### A. 全局功能与工作流 Skill（25 个）

| Skill | 范围 | 调用方式 | 它依赖 / 会调用谁 | 谁会调用它 |
| --- | --- | --- | --- | --- |
| `poteto-mode` | 全局 | **显式** | `agents/poteto-agent.md`、22 个 `playbooks/`、`architect`、`arena`、`swarm`、`interrogate`、`figure-it-out`、`tdd`、`benchmark-checklist`、`technical-writing`、`unslop`、`why`、`ketchup`、`principle-*`（跨层可选：`no-comments`、`show-me-your-work`） | `arena` / `swarm` / `automate-me` / `recall` / `no-prose` / `no-comments` / `show-me-your-work`（引用其子代理规范或风格） |
| `poteto-help` | 全局 | **显式** | 索引全部 skill 文档与 `references/prompting.md`、`recipes.md`（仅作只读查阅） | 无 |
| `in-your-own-words` | 全局 | 显式 + 被调用 | 无（独立叶子） | `interrogate` |
| `sharpen` | 全局 | **显式** | 无（独立叶子） | 无 |
| `reframe` | 全局 | **显式** | 无（独立叶子；可联网查证术语链接） | 无 |
| `bro` | 全局 | 显式 + 被调用 | 无（独立叶子） | `ketchup` |
| `how` | 全局 | 显式 + 被调用 | 宿主只读子代理 | `teach` |
| `why` | 全局 | 显式 + 被调用 | git / PR 历史 | `teach`、`no-comments`、`poteto-mode`（`bug-fix`、`investigation` playbook） |
| `teach` | 全局 | **显式** | `how`、`why`、`unslop` | 无 |
| `recall` | 全局 | **显式** | `automate-me`、`poteto-mode`、`unslop`、当前工作区会话日志 | 无 |
| `ketchup` | 全局 | 显式 + 被调用 | `bro` | `poteto-mode`（`autopilot-full` playbook） |
| `architect` | 全局 | 显式 + 被调用 | 可选 `arena`（多形态权衡时） | `poteto-mode`、`figure-it-out`、`no-comments` |
| `blast-radius` | 全局 | **显式** | 无（可独立运行验证代码） | 无 |
| `tdd` | 全局 | 显式 + 被调用 | 无 | `poteto-mode`（`bug-fix` playbook） |
| `figure-it-out` | 全局 | 显式 + 被调用 | `architect`、`arena`、`poteto-mode`、7 条 `principle-*`（跨层可选：`show-me-your-work`） | `poteto-mode`（无匹配 playbook 时路由） |
| `arena` | 全局 | 显式 + 被调用 | `poteto-mode`（子代理规则）、`principle-prove-it-works`、`principle-redesign-from-first-principles`、`principle-separate-before-serializing-shared-state` | `poteto-mode`、`interrogate`、`figure-it-out`、`architect` |
| `swarm` | 全局 | 显式 + 被调用 | `poteto-mode`（子代理规则） | `poteto-mode`（含 `autopilot-full` playbook） |
| `interrogate` | 全局 | 显式 + 被调用 | `arena`、`in-your-own-words` | `poteto-mode` |
| `benchmark-checklist` | 全局 | 显式 + 被调用 | 无 | `poteto-mode`（`hillclimb`、`perf-issue` playbook）、`principle-explain-the-number` |
| `no-prose` | 全局 | **显式** | `poteto-mode`（引用 `playbooks/eval.md`）、`principle-encode-lessons-in-structure` | 无 |
| `create-verification-skill` | 全局 | **显式** | 含 `references/feature-map-example/`；生成的项目 skill 后续与 `maintain-verification-skill` 配套 | 无 |
| `unslop` | 全局 | 显式 + 被调用 | 无 | `poteto-mode`、`technical-writing`、`teach`、`automate-me`、`recall`、`show-me-your-work` |
| `technical-writing` | 全局 | 显式 + 被调用 | `unslop`（可选与 `swarm` 配合） | `poteto-mode` |
| `reflect` | 全局 | **显式** | 当前对话会话日志 | 无 |
| `automate-me` | 全局 | **显式** | `poteto-mode`、`unslop`、当前工作区会话日志 | `recall`（可选建议） |

### B. 项目级按需 Skill（8 个）

| Skill | 范围 | 调用方式 | 它依赖 / 会调用谁 | 谁会调用它 |
| --- | --- | --- | --- | --- |
| `typescript-best-practices` | 项目 | 显式 + 被调用 | `references/patterns.md`、`principle-boundary-discipline`、`principle-type-system-discipline` | `principle-type-system-discipline`（提及） |
| `no-comments` | 项目 | 显式 + 被调用 | `./agents/comment-sicko.md`（已内置副本）、`architect`、`why`、`poteto-mode`、`principle-fix-root-causes`、`principle-redesign-from-first-principles` | `poteto-mode`（review 前，若该项目已安装） |
| `correct` | 项目 | **显式** | 无（独立工作流） | 无 |
| `show-me-your-work` | 项目 | 显式 + 被调用 | `references/decision-log-template.tsv`、`scripts/log.sh`、`poteto-mode`、`unslop`、`principle-encode-lessons-in-structure` | `poteto-mode`（`autonomous-run`、`autopilot-full`、`hillclimb`、`pause-safely`）、`figure-it-out` |
| `maintain-verification-skill` | 项目 | **显式** | 配套 `create-verification-skill` 生成的本地 `verify-*` skill | 无 |
| `create-formal-verification-skill` | 项目 | **显式** | `statechart`（同在 `project/`）、`maintain-formal-verification-skill` | `maintain-formal-verification-skill` |
| `maintain-formal-verification-skill` | 项目 | **显式** | `create-formal-verification-skill` 生成的模型/性质/验证工具 | `create-formal-verification-skill` |
| `statechart` | 项目 | 显式 + 被调用 | `references/render.md`、`scripts/`（需要本地 TLA+ / Lean 4 工具链） | `create-formal-verification-skill` |

### C. 全局工程原则叶子 Skill（24 个）

全部为：**范围 = `全局` | 调用方式 = `被调用为主`（也可手动 `/principle-xxx` 显式调用，但 `disable-model-invocation: true` 保证平时不自动触发）**。

- **有额外对外引用的 2 条**：
  - `principle-explain-the-number` → 引用 `benchmark-checklist`
  - `principle-type-system-discipline` → 提及 `typescript-best-practices`（项目级）
- **被工作流 skill/playbook 高频显式点名的 15 条**：
  - `principle-prove-it-works`（`poteto-mode`、`arena`、`figure-it-out`、`refactoring`、`session-pickup`、`worktree-cleanup`）
  - `principle-guard-the-context-window`（`session-pickup`、`trace-forensics`、`worktree-cleanup`）
  - `principle-encode-lessons-in-structure`（`no-prose`、`figure-it-out`、`show-me-your-work`、`worktree-cleanup`）
  - `principle-redesign-from-first-principles`（`arena`、`no-comments`、`refactoring`）
  - `principle-separate-before-serializing-shared-state`（`arena`、`figure-it-out`）
  - `principle-fix-root-causes`（`no-comments`）
  - `principle-foundational-thinking`（`figure-it-out`、`refactoring`）
  - `principle-laziness-protocol`（`figure-it-out`、`refactoring`）
  - `principle-sequence-verifiable-units`（`poteto-mode`、`figure-it-out`）
  - `principle-never-block-on-the-human`（`figure-it-out`）
  - `principle-build-the-lever`（`worktree-cleanup`）
  - `principle-model-the-domain`（`feature`、`refactoring`）
  - `principle-minimize-reader-load`、`principle-migrate-callers-then-delete-legacy-apis`、`principle-subtract-before-you-add`（`refactoring`）
- **其余 9 条**（均由 `poteto-mode` 的内置原则索引在匹配触发场景时按需读取）：
  - `principle-attack-the-premise`、`principle-boundary-discipline`、`principle-exhaust-the-design-space`、`principle-experience-first`、`principle-explain-the-number`、`principle-make-operations-idempotent`、`principle-outcome-oriented-execution`、`principle-test-behavior-not-implementation`、`principle-type-system-discipline`

---

## 四、给你的实用调用建议（省心不踩坑）

1. **平时学习 / 读论文 / 写小插件**：直接显式用单个轻量 skill，最省 token：
   - 没想清楚要啥 → `/reframe` 或 `/sharpen`
   - 怕 AI 理解歪 → `/in-your-own-words`
   - 看源码 / 学新概念 → `/how`、`/why`、`/teach`、`/bro`
   - 跑实验看指标 → `/benchmark-checklist`
   - 改英文 README/文档 → `/unslop`、`/technical-writing`
2. **硬核项目复现 / 复杂开发**：只输 `/poteto-mode <任务>`，让它自己按剧本调度 `architect`、`tdd`、`swarm` 和 `principle-*`，不用你记住 57 个名字。
3. **关键 PR / 高风险改动**：手动加一次 `/interrogate` 或 `/blast-radius`（多模型多样性取决于宿主是否支持切不同厂商模型）。
4. **忘词查字典**：随时输 `/poteto-help <我想做的事>`。
5. **想让某个轻量 skill（比如 `benchmark-checklist` 或 `unslop`）以后由 Agent 自动判断调用？** 只需删掉对应 `SKILL.md` 顶部 frontmatter 里的 `disable-model-invocation: true` 一行即可——但**千万别**对 `poteto-mode`、`arena`、`swarm`、`interrogate` 这么做，否则容易误触烧光 token！
