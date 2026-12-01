# WF Agent Workflow

让 Agent 在日常资料目录里工作时保护原件，把草稿和临时文件留在自己的工作区，只把你指定的成果按单任务分文件夹放入 `.wf_output/` 展示（单文件也独立成夹，修订替换的旧版归入该子文件夹内的 `.archive/`）。不同工具或模型使用同一名字时可以接手工作。

## 在聊天中使用

```text
wf-agent-workflow init 剪辑师
把根目录的分镜表改成三分钟版，交付 Excel。
wf-agent-workflow share 把三分钟版分镜表和对白时间点发给配音
```

首次调用工作流时，Agent 会先建齐三个项目目录和当前身份的工作区，再处理任务。接手已有项目时也会先补齐缺少的目录。普通目录中的日常任务沿用常规方式。

另一个聊天可先输入 `wf-agent-workflow list` 查看当前项目里已有的 Agent（只读，不建目录），再输入 `wf-agent-workflow init 配音` 和 `wf-agent-workflow update` 读取交接。新聊天打开已初始化的目录时，默认身份是 `default`。输入 `wf-agent-workflow ignore` 立即退出整个工作流，同条消息和后续任务都按普通方式完成。例如退出后要求“修改技能并推送”，Agent 直接按该请求操作，无需身份分支、仓库锁、交接单或额外的 `merge` 指令。本聊天只有显式执行 `wf-agent-workflow init <Agent 名>` 才会重新启用。文件的具体读写边界、交付物同名处理和归档规则见 [SKILL.md](wf-agent-workflow/SKILL.md)。

输入 `wf-agent-workflow watch` 后，当前 Agent 可在本聊天中直接查阅同项目其他 Agent 的工作区。需要编辑时，先把文件复制到自己的工作区。新聊天需重新开启。

每个身份在自己的 `.memory/` 按时间与会话记日志，按动态分类（一至两层）和固定类型整理用户决定，并积累修改教训。输入 `wf-agent-workflow sync` 后，已核对的决定和教训转存到 `.wf_share/.memory/`，日志留在本身份工作区。例：完成配音交接后，输入 `wf-agent-workflow save 配音交接` 保存流程；下次输入 `wf-agent-workflow load 配音交接` 即可沿用。省略 `save` 的名字时由 Agent 命名。输入 `wf-agent-workflow help` 可查看所有指令。

工作流启用期间修改 Git 仓库时，Agent 先告知目标，在以工作流身份命名的本地分支上工作。例如 `wf-agent-workflow init 剪辑师` 对应本地分支 `剪辑师`。默认把改动放入 `.wf_share/.pull_request/`，由你指定谁来处理。要让当前 Agent 做完就合并，输入 `wf-agent-workflow merge`；要让另一个 Agent 合并某份交接，在它的聊天中输入 `wf-agent-workflow merge <交接编号>`。

本地合并采用 squash 并保留身份分支。自有远程可推送本次更新的 `main`。向其他项目贡献时按上游的分支、提交和 PR 规范执行；需要创建远程 PR 时，明确告诉 Agent。详见[仓库协作规则](wf-agent-workflow/references/git.md)。

## 安装与新聊天识别

把仓库中的 `wf-agent-workflow/` 复制到 Harness 的用户技能目录。Codex 可放在 `~/.agents/skills/wf-agent-workflow/`。然后将下面一段合并进 Harness **每次新聊天会读取**的用户指令。Codex 通常使用 `~/.codex/AGENTS.md`；若启用了自定义 Codex 主目录或全局指令覆盖文件，使用实际生效的文件。跨 Harness 接手时，每个工具均需能读取该 skill 和启动规则。

> 每轮先检查本聊天是否已执行 `wf-agent-workflow ignore`。若已退出，同条消息及后续任务均按普通方式处理；只有用户显式执行有效的 `wf-agent-workflow init <Agent 名>` 才恢复。退出时仍可应用户要求只读执行 `list` 或 `help`。讨论或修改技能本身不会启用它。其他情况下，用户明确要求使用工作流时读取 `wf-agent-workflow/SKILL.md`；新聊天未指定时，只检查工作根目录直属的 `.wf_workspace/`，存在则以 `default` 启用，否则按普通模式工作。启用后先准备项目目录，单独查询或纠正命令用法时跳过建目录。
