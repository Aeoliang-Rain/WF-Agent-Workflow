# WF Agent Workflow

让 Agent 在日常资料目录里工作时保护原件，把草稿和临时文件留在自己的工作区，只把你指定的成果放到一个平铺的展示目录。不同工具或模型使用同一名字时可以接手工作。

## 在聊天中使用

可以在技能标签后面直接写 Agent 名字，下一行写任务。下面的调用会建立或接手 `.wf_workspace/Describe/`。

```text
$wf-agent-workflow Describe
逐张描述图集，按文件名整理结果。
```

```text
wf-agent-workflow init 剪辑师
把根目录的分镜表改成三分钟版，交付 Excel。
wf-agent-workflow share 把三分钟版分镜表和对白时间点发给配音
```

首次调用工作流时，Agent 会先建齐四个项目目录和当前身份的工作区，再处理任务。接手已有项目时也会先补齐缺少的目录。普通目录中的日常任务沿用常规方式。

另一个聊天输入 `wf-agent-workflow init 配音`，然后输入 `wf-agent-workflow update` 读取交接。新聊天打开已初始化的目录时，默认身份是 `default`。输入 `wf-agent-workflow ignore` 可在本聊天退出。文件的具体读写边界、交付物同名处理和归档规则见 [SKILL.md](wf-agent-workflow/SKILL.md)。

## 安装与新聊天识别

把仓库中的 `wf-agent-workflow/` 复制到 Harness 的用户技能目录。Codex 可放在 `~/.agents/skills/wf-agent-workflow/`。然后将下面一段合并进 Harness **每次新聊天会读取**的用户指令。Codex 通常使用 `~/.codex/AGENTS.md`；若启用了自定义 Codex 主目录或全局指令覆盖文件，使用实际生效的文件。跨 Harness 接手时，每个工具均需能读取该 skill 和启动规则。

> 用户明确调用 `wf-agent-workflow` 时，读取用户技能 `wf-agent-workflow/SKILL.md`。建目录前先按 skill 解析指令和名字；首行如 `$wf-agent-workflow Describe` 即以 `Describe` 为身份，后续行是任务。未给名字则沿用本聊天身份，无身份才用 `default`。未调用时，新聊天只在工作根目录直属的 `.wf_workspace/` 已存在时启用。启用后先补齐目录再开始任务。`ignore` 仅在本聊天生效，直到用户再次初始化（含具名简写）。

从旧版升级时，归档旧的 `agent-workspace` skill，让新版负责新任务。既有项目的 `Agents/` 资料仍可保留，是否迁移由项目使用者决定。
