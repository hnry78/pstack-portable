# pstack-portable 跨宿主适配说明

本目录从 [cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack) 拉取并完成去 Cursor 化微调，适配 **Antigravity + DeepSeek Harness + Claude Code**。

## 目录结构

```text
pstack-portable/
├── global/                        # 49 个全局推荐 skill（25 功能/工作流 + 24 principle-*）
├── project/                       # 8 个项目级按需 skill（含完整 references/scripts/agents）
├── agents/                        # poteto-agent.md 与 comment-sicko.md（子代理角色提示词）
├── docs/claude-code-reference.md  # 上游 Claude Code 适配参考文档
├── CROSS_HARNESS.md               # 本文件
└── DEPENDENCIES_AND_INVOCATION.md # 完整依赖关系图与 57 个 skill 调用方式总表
```

> **刻意跳过的 3 个上游 skill**：`make-bot-ui`（Grok Bot + Tailscale）、`ketchup-video`（需额外视频渲染工具链）、`setup-pstack`（强绑定 Cursor `pstack-models.mdc` 且是唯一未设 `disable-model-invocation: true` 的 skill）。

## 已完成的微调

1. **模型策略**：所有硬编码 Cursor 模型标识（`claude-opus-5-5-*`、`claude-fable-5-2-high`、`gemini-4-neon-xhigh`）已统一改为 `inherit-parent`（派生子代理时省略 `model` 参数，直接复用当前对话模型）。若宿主暴露多个不同厂商模型，你仍可手动在提示词中指定多模型对比。
2. **子代理与隔离**：`Task` / `subagent_type` / `environment: "cloud"` / `cloud_base_branch` 已改写为通用子代理调用 + 本地 `git worktree` / 临时目录隔离。
3. **外部工具降级**：`cursor-team-kit`（`/deslop`、`control-ui`、`control-cli`）改为“有宿主等效工具则使用（如浏览器子代理/终端），否则跳过并记一行说明”；`automate-me` 的 `/create-skill` 改为按宿主 `SKILL.md` 格式直接写入目标目录。
4. **会话记录路径（Transcript）**：`recall`、`reflect`、`automate-me`、`show-me-your-work` 与 `eval`/`session-pickup` playbook 已去除 `~/.cursor/projects/*/agent-transcripts/` 硬编码，改为按当前宿主仅读取当前工作区的会话日志。
5. **中文输出适配（混合方案 + 方案 B）**：
   - **全部 57 个 `SKILL.md`、`global/poteto-mode/worker.md` 及 `agents/`（含 `project/no-comments/agents/comment-sicko.md` 副本）** 均追加了面向用户输出层的 `## Output language (中文输出约束)`：对话回复与报告默认使用自然精炼的中文，专业术语首次采用 `中文（English）` 标注，代码/命令/文件路径/API/`principle-*` 原则名保留英文；代码注释、Commit Message、PR 描述与文档跟随目标仓库现有语言。核心工程工作流保持英文，不干扰模型内部思维链（CoT）。
   - **`unslop` 与 `technical-writing` 采用方案 B（渐进式披露拆分）**：`SKILL.md` 内联语言无关核心与中文写作规则，原版全部英文专属细则与稳定编号外置到各自目录的 `references/en-style.md`，中文场景跳过读取英文细则以杜绝上下文污染，英文仓库写作时按需读取。
   - **`teach`、`poteto-mode`、`ketchup`、`poteto-help`、`bro`、`in-your-own-words`、`sharpen`、`reframe`** 已针对性微调原有英文句式/字数限制（如 `plain spoken English`、中文汉字折算、中文冒号与双语术语格式）。
   - 本目录已初始化 Git 仓库并保留英文原版基线提交（Baseline Commit），随时可通过 `git diff` / `git checkout` 对比或回滚。
6. **独立可用性**：`agents/comment-sicko.md` 已额外复制一份到 `project/no-comments/agents/comment-sicko.md`，单独拷贝 `no-comments` 到项目目录也能直接使用。
7. **入口 Skill / Rule 调用追踪（偏序哈斯图 + 单用速查表）**：`global/poteto-help/SKILL.md` 与 `global/poteto-mode/SKILL.md` 新增严格实证口径（Evidence-only）的 `## Skill & Rule Trace (本轮调用追踪)` 规范，并同步在 `global/poteto-mode/worker.md` 与 `agents/poteto-agent.md` 增加子代理实读回报协议。每次任务周期（Task Cycle）实质交付末尾自动输出覆盖功能技能（Skill）、工程原则（Principle）、剧本（Playbook）与宿主级规则（Host Rule）四类的偏序哈斯图（优先 Mermaid `flowchart TD`，纯命令行界面 CLI 宿主自动降级为 Unicode 层次图）与单用速查表，区分「入口路由链」与「非路由 / 常驻规则」；无下游路由时退化折叠为一行。

## 宿主工具映射表

| 原文术语 | Antigravity | Claude Code | DeepSeek Harness |
| --- | --- | --- | --- |
| 全局 skills 目录 | `C:\Users\Lenovo\.gemini\config\skills\` | `~/.claude/skills/` | 你的 DeepSeek Harness 全局 skills 目录 |
| 项目 skills 目录 | `<repo>/.agents/skills/` | `<repo>/.claude/skills/` | `<repo>/.agents/skills/`（或配置路径） |
| 派生子代理 | `invoke_subagent` | `Agent` | 宿主子代理工具（不支持时退化为单线程） |
| 结构化提问 | `ask_question` | `AskUserQuestion` | 宿主提问工具或纯文本选项 |
| 浏览器验证 | `browser` 子代理 | MCP / Playwright 等（无则跳过） | 宿主浏览器工具（无则跳过） |
| 任务清单 | `update_steps` | `TodoWrite` | 回复内 Markdown 列表 |
| 会话记录 | `<appDataDir>/brain/<id>/.system_generated/logs/transcript.jsonl` | `~/.claude/projects/<slug>/<session>.jsonl` | 配置的本地会话日志 |

## 安装示例（Windows PowerShell，按需执行）

### 1. 复制 `global/` 下所有 49 个 skill 到 Antigravity 全局目录

```powershell
# 推荐：先用复制或目录联接（Junction，无需管理员权限）测试
$src = "E:\Projects\pstack-portable\global"
$dst = "C:\Users\Lenovo\.gemini\config\skills"
Get-ChildItem -Path $src -Directory | ForEach-Object {
  New-Item -ItemType Junction -Path (Join-Path $dst $_.Name) -Target $_.FullName
}
```

### 2. 按需挂载单个项目级 skill（例如给某仓库装 `no-comments`）

```powershell
New-Item -ItemType Directory -Force -Path "<你的项目>/.agents/skills" | Out-Null
New-Item -ItemType Junction -Path "<你的项目>/.agents/skills/no-comments" -Target "E:\Projects\pstack-portable\project\no-comments"
```

### 3. 给 Claude Code 挂载（Git Bash / PowerShell 同理）

将目标路径换成 `$HOME\.claude\skills\`（全局）或 `<你的项目>\.claude\skills\`（项目）。

> **小提醒**：因为 `poteto-mode` 和 `figure-it-out` 会引用 `no-comments`、`show-me-your-work`（位于 `project/`），如果某仓库**没装**这两个项目级 skill，在 `poteto-mode` 跑流程时遇到对应步骤会自动跳过或提醒缺失；需要审计日志/清注释的仓库按需挂上即可。
