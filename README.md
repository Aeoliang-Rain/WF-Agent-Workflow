# WF Agent Workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

用一个名字在不同聊天或工具中接续同一份工作。Agent 读当前要求、找回资料、核对验收结果，并把自己的工作留在可追溯的位置。整个 Skill 由文本文件组成，无需安装终端命令或常驻服务。

## 快速开始

把 [wf-agent-workflow/](wf-agent-workflow/) 整个目录复制到工具的技能目录，例如 `~/.agents/skills/wf-agent-workflow/`，保留 `SKILL.md`、`version.json` 与全部 `references/`。从 1.x 更新时请先看[版本与升级](#版本与升级)，并同步更新用到旧指令的启动说明。

首次创建身份并开始一项工作。

```text
wf-agent-workflow agent create 剪辑师
wf-agent-workflow project use 短片
把原始分镜表调整到三分钟，交付 Excel。
```

换一个聊天接手，重新选择需要的子项目。

```text
wf-agent-workflow agent use 剪辑师
wf-agent-workflow project use 短片
核对上次的分镜表，告诉我还差哪些验收材料。
```

不选项目时默认使用整个工作区的 `@global`。`project use @global` 随时返回全局。项目和身份独立，名称不必相关。只接手或切换项目不建空目录。只在有效任务确实需要身份且未选、未点名执行者时使用 `default`。已有收件箱不代表已有身份。

## 聊天命令

在表中指令前加 `wf-agent-workflow`，也可用技能选择器或 `$wf-agent-workflow`。尖括号表示必填，方括号表示可省。只输入组名就看该组帮助。`agent list`、`help` 和 `swarm board` 只读。旧写法提示纠错，不自动执行。

| 指令（省略共同前缀） | 用途 |
| --- | --- |
| `agent create <名字>` | 新建正式身份并启用 |
| `agent use <名字>` | 接手已有身份，不新建 |
| `agent list` | 只读查看身份和聊天状态 |
| `agent watch` | 本聊天可按需只读查阅其他身份的私有工作区 |
| `agent ignore` | 本聊天退出工作流 |
| `project use <项目名>` | 选择子项目，用 `project use @global` 回到全局 |
| `swarm on` | 本聊天开启子代理协作，可直接接任务 |
| `swarm board` | 只读查看分工、进度和阻塞 |
| `swarm off` | 停派、收回在途工作并关闭协作 |
| `share send <内容和收件人>` | 向已有身份或全体发送交接 |
| `share receive` | 接收本人和全体的相关交接 |
| `flow save [流程名]` | 提炼并保存用户要求的流程 |
| `flow load <流程名>` | 在当前聊天载入已有流程 |
| `clean unused` | 清理本人无用临时文件，可留有用缓存 |
| `clean mine` | 清理本人全部可丢弃临时文件，含缓存 |
| `clean all` | 清理各身份临时区，另核验闲置工作副本和公共环境 |
| `merge once <交接编号>` | 只合并指定的本地交接 |
| `merge on` | 本聊天开启持续合并授权 |
| `merge off` | 撤回本聊天持续合并授权 |
| `help [组名]` | 显示速查或指定组的用法 |

## 接手与验收

Agent 在新任务、切换项目、恢复上下文、计划换版、交接和交付时按[读取时机](wf-agent-workflow/SKILL.md#何时读何时写)核对依据。具名项目同时读适用的全局条款和本项目资料。不同范围有冲突时先查证。相关教训在决策、动手和派工前查阅。

| 记录 | 保留什么 |
| --- | --- |
| 个人需求 | 用户实际想达成的目标和必备条件。仅在本工作区按需核对，和项目能力的对应关系只留在个人侧。 |
| 项目需求 | 一条一句，写明项目须在什么条件下实现什么结果，附稳定编号、版本和验收依据。 |
| 决定 | 用户当时的取舍，包括背景、理由、代价、否决项和何时需要重评。 |
| 指定项 | 具体值、约束或做法及适用范围。不从一个给定值推测其他偏好。 |
| 工作日志 | 每个身份按月维护，每项任务一节。能找到输入、做过的工作、成果位置、验证范围和下一步。 |
| 错误教训 | 同一主题用同一文件，复发补原条目，说明下次何时检查什么。 |

两类需求的新增、修改、删除都要**二次确认**。Agent 先展示本次最短差异，用户明确同意哪些就落实哪些。修改过的草稿重新复核。批准计划、完成交接或通过测试都不会自动修改要求。例如下面的修改只需核对一行。

> 短片 · 项目需求 R-05 v1 → v2　导出保留批注 → 在线和离线导出都保留批注。

计划换版后，即使离线打开和联网导出批注两项都通过，仍然缺少离线导出并复查批注的验证。Agent 要逐条找到新用例、已确认的变更依据或缺口，按实际环境、动作、预期、结果和证据说明能证明什么。参见[六类模板与复核办法](wf-agent-workflow/references/memory.md)。

## 工作区布局

只按实际用途建目录。下图中的 `<范围>` 代表 `@global` 或选定的项目名。

```text
项目/
├── .wf_output/<首次提交时间>_<Agent名>_<交付物概括>/
└── .wf_workspace/
    ├── wf.json
    ├── projects/
    │   ├── .git/
    │   └── <范围>/
    │       ├── requirement.md
    │       ├── decision/<主题>.md
    │       └── directive/<主题>.md
    ├── personal/<范围>.md
    ├── agents/<名字>/
    │   ├── .memory/
    │   │   ├── log/YYYY-MM.md
    │   │   └── mistake/<主题>.md
    │   └── 必须保留的独有工作
    ├── subagents/<主身份>/<成员>/
    │   ├── .memory/
    │   └── 长期保留的工作资料
    ├── share/
    │   ├── .memory/workflow/<流程名>.md
    │   ├── <收件人或 @all>/<交接编号>/
    │   ├── .lock/
    │   └── .pull_request/<交接编号>/
    ├── working/<名字>/
    ├── runtime/
    └── temp/<名字>/
```

**归档项目时，少了这份材料会丢失工作吗？** 原件默认只读。身份和成员目录保留必要的编辑源、无法重现的资料和独有改动。`working/` 用于工作中需要保护的副本，`runtime/` 复用可重建的工具和环境，`temp/` 放可丢弃的中间文件和缓存。可靠仓库已保存的工作记下位置和版本即可。

[交付目录](wf-agent-workflow/references/files.md#交付与修订)只放用户指定的当前成品。单文件也按任务建夹，默认用本地时间 `YYYYMMDD-HHmmss` 作前缀，重名加序号。同一任务修订沿用原目录，先核对用户修改。用户自行保存、取走或删除成品。工作流不保留展示历史，也不会主动补回已删除的文件。

任务结束自动清理本任务失去用途的临时文件。手动三档清理见[清理与并发](wf-agent-workflow/references/cleanup.md)。只有 `clean all` 可以检查闲置工作副本和公共环境。仍有占用、独有工作或来源不明时跳过。清理不打包，不删除用户仓库、长期资料和交付物，清理后可继续工作。

## 交接和协作

`agent watch` 只在当前聊天开启按需跨身份只读。`share send` 一次核对所有收件人，有人不存在就整批不发。`share receive` 只接收本人和 `@all` 的相关资料，完整复制正文与附件并写下接收记录后才清理定向包。广播保留到用户明确撤下。详见[共享交接](wf-agent-workflow/references/files.md#共享交接)。

### Swarm 子代理协作

在聊天里输入 `$wf-agent-workflow swarm on` 即可开启。单独开启不建目录。已有身份会沿用，未选身份时按正常任务的 `default` 规则处理。也可以像其他聊天命令一样写成 `wf-agent-workflow swarm on`，直接带上任务。

```text
$wf-agent-workflow swarm on
根据南区和北区的两份销售记录，分别做月报。请另一名成员对照原表核对退货和总额。
```

主对话分配工作、解决冲突、跟进验收并统一交付。独立部分可并行处理，同一文件同时只有一名负责人。复核者检查实际结果，有问题就退给负责人修正后再验。主对话可以做必要的核查和衔接。你可以随时补充要求。

主对话按子任务难度[选择模型与推理强度](wf-agent-workflow/references/swarm.md#模型与推理强度)。只有简单子任务可以换模型。其余子任务沿用主对话模型，按难度自动调整推理强度。最难的子任务与主对话的模型和推理强度完全一致。

例如，按固定格式汇总月报可以用轻量模型。若发现两区对跨月退货的统计口径有冲突，需要分析差异，就先切回主对话模型，再按排查难度设置推理强度。

- `$wf-agent-workflow swarm board` 查看当前分工、进度和阻塞，直接在聊天里显示。
- `$wf-agent-workflow swarm off` 关闭协作，保留工作流身份。模式在同一聊天中跨任务生效，新聊天默认关闭。`agent ignore` 一并关闭协作。
- 模型和推理强度的选择受用户要求与当前工具能力限制，无需额外服务。没有委派能力时会说明并在授权内顺序完成。必须独立完成的部分会标注为受阻。

子代理的工作和私有记忆长期保存在 `.wf_workspace/subagents/<主身份>/<成员>/`。调度的 Agent 自行取名、决定复用还是新建。例如 `subagents/剪辑师/字幕/` 可以保留字幕源稿和自己的 `.memory/`，不会给 `agents/` 增加“字幕”身份。换工具时可以接续材料，能否恢复原线程取决于工具。详见[分工与验收](wf-agent-workflow/references/swarm.md)。

## 两处 Git 的用途

[项目记忆仓库](wf-agent-workflow/references/history.md)在 `.wf_workspace/projects/` 内，只跟踪项目需求、决定和指定项。所有范围共用一个本地 `main`。由实际记录的 Agent 署名，说明改动和理由。不设远程，不推送。首次写入时若 Git 不可用，可先用 Markdown 记录并说明历史缺口。工作区的私有资料不能加入业务仓库。

[业务仓库](wf-agent-workflow/references/git.md)按 Git 公共目录分别取锁，保留用户原有署名和已有改动。在本地身份分支开发，例如 `Skill Maker` 使用 `Skill-Maker`，身份分支只留本地。没有合并授权时通过 `.wf_workspace/share/.pull_request/` 留下本地交接。`merge once <交接编号>` 只处理指定交接。`merge on` 开启本聊天的持续合并授权，`merge off` 撤回。默认本地 squash 到 `main`。自有远程可按仓库规则同步更新后的 `main`，向上游提 PR 需要用户明确指令。

## 版本与升级

[技能 2.0.0](wf-agent-workflow/version.json) 使用工作区格式 4。安装只更新技能。若想先检查某个工作区，在该项目中明确要求“只做工作区迁移预检，不写入”。`agent use` 接手本身也不会升级。

- **指令变化**　新建用 `agent create`，接手用 `agent use`。1.x 的裸指令不能沿用。旧版私有与共享写入开关已取消。请按[旧指令对照](wf-agent-workflow/references/migrations.md#旧指令对照)更新常用提示和已保存的流程。
- **首次正常写入或明确要求升级时**　先核验全部步骤、旧写入者和活动任务。格式 1 整体移动临时区，格式 2 保留成员目录名，格式 3 保留项目与个人资料位置，按相邻版本核验后更新 `wf.json`。遇到占用、重名或不明状态先保留现场。不能让旧技能继续写入已升级的项目。
- **旧资料**　旧日志、决定、教训、流程及已收资料保留原位和权限。接手时仍查相关旧资料，重要目标经用户复核后再纳入新需求。不会批量搬入 Git。无版本工作区不自动打标，高版本不降级。详见[迁移、恢复与接续](wf-agent-workflow/references/migrations.md)。

## 新聊天启动规则

若工具需要额外的启动规则，可在每次新聊天会读取的用户指令文件中加入以下内容。

> 已受派的子代理只执行分工。主对话先检查本聊天是否已执行 `wf-agent-workflow agent ignore`。退出后同条和后续任务都按普通方式处理，直到用户显式 `agent use` 或 `agent create` 成功。退出期间仍可按要求只读执行 `agent list` 或 `help`。讨论、引用或修改技能不算启动。其余情况下，用户明确使用工作流或新聊天根目录直属的 `.wf_workspace/` 存在时，先读 [wf-agent-workflow/SKILL.md](wf-agent-workflow/SKILL.md)。核对命令、版本和全部点名身份。项目默认 `@global`，接手、开工、恢复、换版和交付按主入口核对要求。仅用户显式 `swarm on` 后持续启用子代理协作，直到关闭或退出。

## 维护

请阅读[贡献指南](CONTRIBUTING.md)。修改技能规范时同步维护公开文档与版本说明。本项目采用 [MIT 许可证](LICENSE)。
