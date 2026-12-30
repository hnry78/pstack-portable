# poteto-skills-Chinese

本仓库基于 [cursor/plugins 中的 pstack](https://github.com/cursor/plugins/tree/main/pstack) 移除 Cursor 绑定，并完成中文输出与跨宿主（cross-harness）适配，供 Antigravity、Claude Code 与 DeepSeek Harness 使用。全仓包含 57 个 skill，所有子代理默认以 `inherit-parent` 复用当前对话模型。全部 `SKILL.md` 均设置了 `disable-model-invocation: true`，不会在普通对话中自动触发。

## 目录结构

仓库根目录按用途分为 4 个目录与 3 份说明文档：

```text
pstack-portable/
├── global/                        # 49 个全局 skill（25 个功能与工作流 + 24 个 principle-*）
│   └── poteto-mode/playbooks/     # 22 份内置剧本（playbook）
├── project/                       # 8 个项目级按需 skill
├── agents/                        # 2 份子代理角色提示词（poteto-agent.md、comment-sicko.md）
├── docs/                          # 1 份上游参考文档（claude-code-reference.md）
├── README.md                      # 项目入口与安装使用指南
├── CROSS_HARNESS.md               # 跨宿主适配说明、微调清单与工具映射表
└── DEPENDENCIES_AND_INVOCATION.md # 依赖关系图与 57 个 skill 调用方式全表
```

在仓库根目录运行以下 PowerShell 命令，重新核对顶层目录与全部计数：

```powershell
Get-ChildItem -Name | Out-Host

$globalDirs = Get-ChildItem -Directory global
$principles = $globalDirs | Where-Object { $_.Name -like 'principle-*' }
$projectDirs = Get-ChildItem -Directory project
$skillFiles = Get-ChildItem -Recurse -Filter SKILL.md global, project
$explicitOnly = $skillFiles | Select-String -Pattern '^disable-model-invocation:\s*true\s*$'

[PSCustomObject]@{
  GlobalTotal            = $globalDirs.Count
  GlobalFunctional       = $globalDirs.Count - $principles.Count
  GlobalPrinciples       = $principles.Count
  ProjectTotal           = $projectDirs.Count
  TotalSkillFiles        = $skillFiles.Count
  DisableModelInvocation = $explicitOnly.Count
  Playbooks              = (Get-ChildItem -File global\poteto-mode\playbooks).Count
  AgentPrompts           = (Get-ChildItem -File agents).Count
  Docs                   = (Get-ChildItem -File docs).Count
}
```

## 安装

执行安装命令前，先确认以下条件：

- 日常使用只需安装 `global/` 下的 49 个全局 skill；`project/` 下的 8 个 skill 仅在需要代码注释清理、决策日志或形式化验证的仓库中按需挂载。
- 在 Windows PowerShell 中创建目录联接（Junction）无需管理员权限，且仓库拉取更新后目标目录会同步生效；如需独立副本，改用 `Copy-Item -Recurse`。
- 若目标目录中已有同名目录或联接，先删除旧条目再重新执行命令，避免命令报错。

三个宿主的默认路径对照如下：

| 宿主 | 全局 skill 目录 | 项目 skill 目录 |
| --- | --- | --- |
| Antigravity | `$HOME\.gemini\config\skills`（macOS / Linux：`~/.gemini/config/skills`） | `<目标仓库>/.agents/skills/` |
| Claude Code | `$HOME\.claude\skills`（macOS / Linux：`~/.claude/skills`） | `<目标仓库>/.claude/skills/` |
| DeepSeek Harness | 你配置的全局 skill 目录 | `<目标仓库>/.agents/skills/`（或配置路径） |

### 安装全局 skill

切换到本仓库根目录，按操作系统与宿主选择对应命令运行：

- Windows PowerShell：将 `$dst` 设为上表对应的全局 skill 目录并创建目录联接。以下以 Antigravity 为例；给 Claude Code 安装时改为 `Join-Path $HOME ".claude\skills"`，给 DeepSeek Harness 安装时改为你配置的目录。

  ```powershell
  $dst = Join-Path $HOME ".gemini\config\skills"
  New-Item -ItemType Directory -Force -Path $dst | Out-Null
  Get-ChildItem -Path ".\global" -Directory | ForEach-Object {
    New-Item -ItemType Junction -Path (Join-Path $dst $_.Name) -Target $_.FullName
  }
  ```

- macOS、Linux 或 Git Bash：将 `DST` 设为对应宿主的全局 skill 目录并创建符号链接（symlink）。以下以 Claude Code 为例。

  ```bash
  DST="$HOME/.claude/skills"
  mkdir -p "$DST"
  for dir in "$PWD"/global/*/; do
    ln -sfn "${dir%/}" "$DST/$(basename "$dir")"
  done
  ```

`/poteto-mode` 会指示子代理直接读取 `poteto-mode/SKILL.md`，一般无需单独安装 `agents/poteto-agent.md`。若你的宿主需要显式注册子代理角色文件，再把 `agents/poteto-agent.md` 放入该宿主的 `agents` 目录。

### 按需安装项目级 skill

`project/` 目录包含 8 个项目级 skill：`correct`、`create-formal-verification-skill`、`maintain-formal-verification-skill`、`maintain-verification-skill`、`no-comments`、`show-me-your-work`、`statechart` 与 `typescript-best-practices`。`no-comments` 目录内自带 `comment-sicko.md` 副本，单独挂载即可运行。某仓库未安装 `no-comments` 或 `show-me-your-work` 时，`/poteto-mode` 遇到对应步骤会自动跳过。

切换到本仓库根目录，按操作系统执行命令挂载单个项目级 skill。以下示例将 `no-comments` 挂到 Antigravity 或 DeepSeek Harness 的 `.agents/skills/`；给 Claude Code 安装时将目标路径改为 `.claude\skills` 或 `.claude/skills`：

- Windows PowerShell：

  ```powershell
  $targetRepo = "<目标仓库路径>"
  $skillName = "no-comments"
  $dst = Join-Path $targetRepo ".agents\skills"
  New-Item -ItemType Directory -Force -Path $dst | Out-Null
  New-Item -ItemType Junction -Path (Join-Path $dst $skillName) -Target (Resolve-Path "project\$skillName").Path
  ```

- macOS、Linux 或 Git Bash：

  ```bash
  TARGET_REPO="<目标仓库路径>"
  SKILL_NAME="no-comments"
  mkdir -p "$TARGET_REPO/.agents/skills"
  ln -sfn "$PWD/project/$SKILL_NAME" "$TARGET_REPO/.agents/skills/$SKILL_NAME"
  ```

## 常用入口

所有 skill 均需在消息开头输入 `/<skill名称>` 显式调用。按任务复杂度选择对应入口：

| 场景 | 入口 | 作用 |
| --- | --- | --- |
| 不确定该用哪个 skill | `/poteto-help <问题>` | 给出选型建议与可直接发送的提示词，不直接启动任务 |
| 复杂开发、重构、排障或交付 | `/poteto-mode <目标与完成标准>` | 匹配 22 份内置剧本，按需串联子代理、下游 skill 与 24 条工程原则 |
| 澄清需求与打磨提示词 | `/in-your-own-words`、`/sharpen`、`/reframe` | 复述核对理解、深化提示词、补齐专业术语与跨领域视角 |
| 阅读代码与追查背景 | `/how`、`/why`、`/teach`、`/bro` | 查现状位置、追设计原因、通俗讲解改动或用直白话重述回复 |
| 代码审查与指标核查 | `/interrogate`、`/blast-radius`、`/tdd`、`/benchmark-checklist` | 对抗式评审 diff、排查外溢风险、测试先行、校验性能数据 |
| 写文档与去 AI 腔 | `/technical-writing`、`/unslop` | 按规范编写 README、RFC、PR 描述与提交信息（commit message），清除文字里的 AI 腔 |

`/poteto-help` 与 `/poteto-mode` 在每次任务周期实质交付末尾会自动附上本轮实读的 Skill / Rule 偏序哈斯图（优先 Mermaid，CLI 宿主降级为纯文本树）与单用速查表，标注每项是否由入口路由及下次单独调用的 `/命令`；若本轮未路由其他下游条目，则退化折叠为一行说明。

## 延伸阅读

本页只涵盖仓库结构、安装方式与常用入口，详细适配细节与全量索引见以下文档：

- [CROSS_HARNESS.md](CROSS_HARNESS.md)：跳过的 3 个上游 skill（`make-bot-ui`、`ketchup-video`、`setup-pstack`）、模型与会话日志微调、中文输出适配机制以及宿主工具映射表。
- [DEPENDENCIES_AND_INVOCATION.md](DEPENDENCIES_AND_INVOCATION.md)：Mermaid 依赖关系图、全部 57 个 skill 的调用方式总表与搭配建议。
- [docs/claude-code-reference.md](docs/claude-code-reference.md)：上游 Cursor 与 Claude Code 的工具名、子代理字段、模型参数和路径映射对照。
