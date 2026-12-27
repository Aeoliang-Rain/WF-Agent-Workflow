# WF Agent Workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

WF Agent Workflow 是一套跨工具、跨模型的文件协作约定。用聊天指令指定 Agent 的名字，换窗口或工具后仍可接手同一个项目。无需安装终端命令或常驻服务。

## 快速开始

把 [wf-agent-workflow/](wf-agent-workflow/) 整个目录复制到工具的技能目录，例如 `~/.agents/skills/wf-agent-workflow/`。保留 `SKILL.md`、`version.json` 和 `references/` 下的全部文件。多个工具协作时确认使用兼容的工作区格式。**已有无版本项目请先看[版本与升级](#版本与升级)**。

例如，在同一项目的不同聊天中分工制作分镜表。

```text
wf-agent-workflow create 配音
```

```text
wf-agent-workflow create 剪辑师
把原始分镜表调整到三分钟，交付 Excel。
wf-agent-workflow share 把三分钟版分镜表和对白时间点发给配音
```

```text
wf-agent-workflow init 配音
wf-agent-workflow update
wf-agent-workflow clean
```

`create` 创建并立即启用，`init` 只接手已有身份。新旧名字不能混用，收件箱不代表已有身份。多人交接会一次核对所有收件人，有人不存在就整批不发。`clean` 后可以立即继续工作。

## 项目文件

工作流只在项目根目录按需建立 `.wf_output/` 和 `.wf_workspace/`。只有实际使用的分类、身份、环境和任务才会创建。

```text
项目/
├── .wf_output/
│   └── <首次提交时间>_<Agent名>_<交付物概括>/
└── .wf_workspace/
    ├── wf.json
    ├── agents/<名字>/
    │   ├── .memory/
    │   └── 需要保留的独有工作
    ├── share/
    │   ├── .memory/
    │   ├── <收件人或 @all>/<交接编号>/
    │   ├── .lock/
    │   └── .pull_request/<交接编号>/
    ├── working/<名字>/
    ├── runtime/
    └── temp/<名字>/
```

**如果今天你自己归档项目，少了这份材料会丢失工作吗？** 这个问题决定文件放在哪里。

| 材料 | 存放方式 |
| --- | --- |
| 原件与已有仓库 | 留在原处。原件默认只读，授权修改的仓库按协作规则处理。已有外置或远程仓库可靠保存所需状态时无需另留仓库副本。 |
| 必须保留的独有工作 | `agents/<名字>/` 保留必要的编辑源、不可复现输入、尚未转存的独有改动等。Agent 自行决定是否保留最新工作版，每项任务无需固定再复制一份。 |
| 工作中需要保护的副本 | `working/<名字>/` 放准备修改的临时克隆、要跨会话继续处理的工程副本。自动收尾、`clear` 和 `clean` 都保留它。工作完成后，先把需要留存的独有工作保存到可靠位置。 |
| 高成本、可重建的公共环境 | `runtime/` 复用工具链、虚拟环境和依赖。冲突版本分开，禁止把唯一工作成果放进环境里。 |
| 可丢弃的工作文件 | `.wf_workspace/temp/<名字>/` 存放截图、解压件、试验脚本、构建结果、渲染帧和只用于读取或测试、可重新取得的干净克隆。仅为加速修订保留的缓存也放这里。 |
| 用户指定的成品 | `.wf_output/` 只展示当前版本。单文件也按任务独立建夹。默认使用本地时间 `YYYYMMDD-HHmmss` 前缀，重名加序号。同任务沿用原名，修订前核对用户修改。你自行取走、删除或备份，工作流不保存交付历史，也不会自行补回已删除的文件。 |

任务完成时 Agent 自动清掉本任务已无用途的临时文件。手动 `clear` 可保留有用缓存，`clean` 连同本人可删缓存一起清掉，`cleanall` 还处理其他身份的临时区，并逐项核验已完成的工作副本及可重建的空闲公共环境。三者都不删除用户仓库、交付物、私有长期材料或共享资料。有占用、来源不明或仍有独有工作时会跳过并告知。若有工作副本跳过，归档前须保留或先转存其中的独有工作。清理不打包、不停用任何身份，项目由用户自行归档。详见[清理与并发](wf-agent-workflow/references/cleanup.md)。

## 聊天命令

在表中指令前加 `wf-agent-workflow`。尖括号表示必填，方括号表示可省。`list`、`help` 不启用工作流、不创建文件。

| 指令（省略共同前缀） | 用途 |
| --- | --- |
| `create <Agent 名>` | 新建身份并立即以该身份启用 |
| `init <Agent 名>` | 接手已有身份 |
| `ignore` | 本聊天退出工作流 |
| `list` | 只读查看已有身份和当前状态 |
| `watch` | 本聊天可只读查阅其他身份的私有区 |
| `share <内容和收件人>` | 向已有身份或全体发送交接 |
| `update` | 接收本人或全体的新交接 |
| `clear` | 清除本人无用的临时文件，可留有复用价值的缓存 |
| `clean` | 清除本人全部可丢弃的临时文件，含缓存 |
| `cleanall` | 清理各身份临时区，核验后回收可恢复的闲置工作副本和公共环境 |
| `together` | 本聊天后续决定和教训写入共享记忆 |
| `separate` | 切回默认私有记忆写入模式 |
| `save [流程名]` | 总结并保存本次对话中用户要求的流程 |
| `load <流程名>` | 在当前聊天载入已保存的流程 |
| `merge [交接编号]` | 开启本聊天的合并授权，或只合并指定的一份本地交接 |
| `help` | 显示本表 |

## 共享与记忆

- 身份默认隔离，`watch` 仅在本聊天开启跨身份只读权限。`share` 按用户授权发送 `message.md` 和可选的 `files/` 附件。`update` 只接收本人和 `@all` 的相关交接，完整复制并留下接收记录后才清理定向包。广播保留到用户明确撤下。
- [记忆规则](wf-agent-workflow/references/memory.md)将私有与共享记忆分别放在 `agents/<名字>/.memory/` 和 `share/.memory/`。私有 `log/` 每次聊天一份，以时间和会话标识命名。`decision/<主题>.md`、`mistake/<主题>.md` 分别按主题追加决定和教训，按条目标识追溯更正。没有内容就不建目录。
- 新聊天默认 `separate`。`together` 只切换此后决定与教训的写入位置，不复制历史，聊天日志始终私有。`save` 和 `load` 使用共享记忆下的 `workflow/<流程名>.md`。

## Git 协作

按[仓库规则](wf-agent-workflow/references/git.md)以真实的 Git 公共目录区分仓库，在 `.wf_workspace/share/.lock/` 分别取锁。保留用户署名和已有改动。在本地身份分支开发，例如 `Skill Maker` 使用 `Skill-Maker`。身份分支只留在本地。克隆前核实是否有可复用的仓库，回收自建副本前核实所需的提交、未提交内容及其他独有状态已可靠保存。配置了远程地址并不能证明这些内容都有副本。

没有合并授权时，完成验证并提交后在 `.wf_workspace/share/.pull_request/` 留下本地交接。`wf-agent-workflow merge` 开启本聊天直接合并授权，默认本地 squash 到 `main`，可随时撤回。`wf-agent-workflow merge <交接编号>` 只授权处理所指交接。自有远程可按仓库规则同步更新后的 `main`，向上游提 PR 需明确指令。

## 版本与升级

[技能 1.1.0](wf-agent-workflow/version.json) 使用工作区格式 2。由格式 1 升级时，首次正常写入前将项目根目录的 `.wf_temp/` 整体移到 `.wf_workspace/temp/`，保留原身份名和文件。没有临时文件就不预建目录。遇到占用或路径冲突时先停下，不合并或覆盖文件。

`.wf_workspace/wf.json` 记录 `workspaceFormat` 和最近创建或升级该格式的 `skillVersion`。只更新技能不一定要改项目。格式变更按[迁移说明](wf-agent-workflow/references/migrations.md)逐版核验，成功后才更新格式号，遇到更新的格式不降级。

没有 `wf.json` 的既有目录保留原样，本版不补做早期格式迁移。旧项目可继续用原配技能，新版只读盘点可辨认的旧布局。切勿手工补一个版本号或让新旧技能混写同一项目。

## 新聊天启动规则

如使用的工具需要额外的启动规则，可在每次新聊天会读取的用户指令文件中加入以下内容。

> 每轮先检查本聊天是否执行过 `wf-agent-workflow ignore`。若已退出，同条及后续任务都按普通方式处理，直到用户显式执行 `init` 或 `create` 并成功启用。退出时仍可按要求只读执行 `list` 或 `help`。讨论或修改技能本身不会启用工作流。其余情况下，用户明确要求使用工作流或新聊天根目录直属的 `.wf_workspace/` 已存在时，读取 [wf-agent-workflow/SKILL.md](wf-agent-workflow/SKILL.md)，否则按普通方式工作。先核验命令、工作区版本和所有点名的身份。只有未选身份的普通任务可以自动使用 `default`。查询、纠错、清理不走常规初始化流程。

`ignore` 清除本聊天的身份、跨身份查阅、合并授权和共享写入模式，不改变用户与仓库原有的权限。

## 维护

请阅读[贡献指南](CONTRIBUTING.md)。修改技能规范时同步维护公开文档与版本说明。本项目采用 [MIT 许可证](LICENSE)。
