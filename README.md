# WF Agent Workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一套纯文件约定的跨工具、跨模型 AI Agent 协作工作流 Skill。只需在聊天中输入指令（无需安装终端命令或额外依赖），就能让多个 Agent 在同一日常资料目录或 Git 仓库中**保护原件、隔离草稿、规范交付、沉淀记忆、安全协作**。

> **核心理念**：工作流身份由你起的名字决定（如 `剪辑师`、`Skill Maker`），与具体使用的模型或 Agent 客户端（Codex、Claude Code、Antigravity 等）无关；不同聊天、不同工具只要启用同一身份，就能直接接手工作。

---

## 解决什么问题

- **保护原件，杜绝目录污染**：Agent 直接在日常工作目录改文档、跑脚本、解压缩，极易改动原件或留下满地临时文件。本工作流将原件默认为只读，所有草稿、缓存与中间产物隔离在各自私有工作区，仅把用户指定的最终成果输出到 `.wf_output/`（并同步归档至 `.wf_archive/`）。
- **跨会话与跨工具无缝接手**：对话换了窗口或切换了模型/客户端后，记忆断层、重复踩坑。本工作流通过结构化的会话日志、分类决策与修改教训，把上下文沉淀在项目目录内。
- **多 Agent 协作与交接可控**：不同角色之间通过 `.wf_share/` 显式收发带说明和附件的独立交接包，也可按需开启当前聊天的 `watch` 只读查阅，不串改彼此工作区。
- **多 Agent 改同一 Git 仓库不打架**：通过按仓库独立加锁、以工作流具名身份建立本地分支、默认生成本地合并交接、显式 `merge` 才合入并推送、严守用户原有 Git 署名，避免分支冲突、误推送和署名污染。
- **默认零侵入、随时可退出**：普通目录默认沿用常规方式；仅在显式调用或根目录已有 `.wf_workspace/` 时生效，且随时可发 `wf-agent-workflow ignore` 彻底退出本聊天的工作流。

---

## 核心能力

### 1. 具名身份、原件保护与只读查阅
- 首次使用新名字时，`wf-agent-workflow create <Agent 名>` 会创建工作区并立即以该身份开始工作。重名时提示改用 `init`，保留原身份和文件。
- 再次使用已有名字时，`wf-agent-workflow init <Agent 名>` 接手 `.wf_workspace/<Agent 名>/`。只在普通任务未选身份时自动使用 `default`。显式 `init default` 也要求工作区已经存在。
- 点名收件人、查阅对象或交接处理人时，先核对项目中已有的 Agent。名字不存在会指出缺失者并停下相关操作。只有收件箱的旧名字需先 `create`，旧交接会保留。
- `wf-agent-workflow list` 只读盘点当前项目已有的 Agent 身份与共享收件人，不建目录、不改变聊天状态。
- `wf-agent-workflow watch` 仅在当前聊天开启跨工作区只读权限，按需查阅其他身份文件，需要编辑时先复制到自己工作区。

### 2. 单任务交付与同步归档
- 最终交付物统一按单任务放入 `.wf_output/<任务目录>/`（**单文件任务同样独立建夹**，不在 `.wf_output/` 根目录散放文件）。默认命名为 `<首次提交时间>_<Agent名>_<交付物概括>`（`YYYYMMDD-HHmmss` 置前以便按时间排序，同秒冲突自动加序号），确保不同 Agent、不同任务无命名冲突；同任务后续修订沿用原目录名（兼容保留旧项目既有目录名）。
- **输出与归档同步进行**：每次交付（含首次交付与后续修订）都会将独立副本同时输出到 `.wf_output/<任务目录>/` 与 `.wf_archive/<任务目录>/<YYYYMMDD-HHmmss>/`，多 Agent 并发发布统一通过 `.wf_archive/.publish-lock/` 串行化保护。
- **`.wf_output/` 可随时删除**：展示目录仅存放交付副本（不内嵌归档与锁目录），用户可随时取走或删除任意任务目录乃至整个 `.wf_output/`，不会丢失归档历史，也不影响后续从私有工作区继续修订。

### 3. 共享交接与广播
- `wf-agent-workflow share` 向已有 Agent 或广播频道 `@all` 发送独立交接包（包含 UTF-8 `message.md` 与可选 `files/` 附件）。多人分享时，任一收件人缺失则整批不发送。仅在明确要求广播时使用 `@all`。
- `wf-agent-workflow update` 接收本人或 `@all` 的相关交接，完整复制到私有区并写下消费记录；定向交接确认消费后自动清理原包，广播包由各身份独立记录消费。

### 4. 结构化对话与项目记忆
每个身份维护自己的 `.wf_workspace/<身份>/.memory/`，项目共享记忆位于 `.wf_share/.memory/`（详见 [记忆规则](wf-agent-workflow/references/memory.md)）：
- **会话日志（`log/`，仅私有）**：一聊天一文件，命名为 `YYYYMMDD-HHmmss_<会话标识>_<会话简题>.md`，文件头记录完整会话 ID，兼顾时间排序、检索与唯一性。
- **用户决定（`decision/`，私有与共享）**：采用**动态分类 + 固定类型**双维度管理：
  - **动态分类（目录层级）**：Agent 依项目主题自主维护**至少一层、最多两层**分类目录（不平铺在根层），分类过多时自动拆层整理。
  - **固定类型（文件名）**：统一命名为 `YYYYMMDD-HHmmss_<类型>_<简短标题>.md`，由技能固定 6 类：`scope`（目标与范围）、`rule`（规则与约束）、`design`（方案与选型）、`style`（风格与呈现）、`process`（流程与协作）、`exception`（特例与豁免）。
- **修改教训（`mistake/`，私有与共享）**：小项目平铺、大项目自动按源目录层级镜像归档，修改文件前先按源路径核查避坑。
- **私有 / 共享写入模式与流程复用**：新聊天默认处于 `separate` 模式，接下来的决定与教训仅写入本身份私有记忆；执行 `wf-agent-workflow together` 后，本聊天接下来的决定与教训直接写入项目共享记忆（不自动复制私有区既有记录），随时可用 `wf-agent-workflow separate` 切回。`log/` 始终保留在私有区，`save` / `load` 单独管理共享可复用工作流程（`workflow/`）。

### 5. 多 Agent Git 仓库协作
启用工作流期间修改本地 Git 仓库时遵循 [仓库协作规则](wf-agent-workflow/references/git.md)：
- **本地身份分支**：始终以当前 Agent 在本技能中的**工作流身份名**命名（而非模型、Harness 或 Git 用户名），例如 `剪辑师` → `剪辑师`、`Skill Maker` → `Skill-Maker`（含空格或 Git 非法字符时优先转可读连字符名，冲突时加短哈希后缀，极端情况回退十六进制）。本地身份分支永久留在本地，禁止推送远端。
- **按仓库独立加锁**：基于仓库真实 `git-common-dir` 路径哈希在 `.wf_share/.lock/` 独占取锁；占锁时先在私有工作区克隆并继续，互不干扰。
- **默认本地交接，按会话开启 `merge` 授权**：本聊天未开启 `wf-agent-workflow merge` 授权时，仅提交至身份分支并在 `.wf_share/.pull_request/` 发布交接单；发出 `wf-agent-workflow merge` 即开启本聊天的合并授权（整个会话有效，不写入磁盘，新聊天默认关闭，可随时撤回，`ignore` 时清除），当前 Agent 完成验证后可直接 squash 合入目标分支（默认 `main`）并按归属规则同步推送自有远程 `main`，向上游提 PR 则另由用户指令决定。`wf-agent-workflow merge <交接编号>` 仅合并所指单份交接，不顺带开启后续会话的合并授权。
- **严守用户署名**：沿用用户原有 Git 作者/提交者配置，不覆盖署名，不追加 `Co-authored-by`。

### 6. 随时退出工作流（`ignore`）
- 发送 `wf-agent-workflow ignore` 立即退出本聊天的整个工作流（含同条消息后续任务），之后全部按普通方式工作，无需身份分支、仓库锁、交接单或 `merge` 指令。
- 退出状态持续至本聊天显式执行 `init` 或 `create` 并成功启用。退出期间仍可只读使用 `list` 与 `help`，不能清理工作区。

### 7. 清理工作区并进入归档状态
- `wf-agent-workflow clean` 只清理当前 Agent。`wf-agent-workflow cleanall` 涵盖本项目所有已有 Agent，含当前身份。两条命令均不带参数。
- 清除确认已用完的临时文件和可以从保留材料重建的产物，如缓存、预览帧和编译输出。保留记忆、源文件、必要成品、交接副本、未提交的工作和用途不明的材料。占用或异常的工作区会跳过并报告。
- 归档后的工作区留在原处，`list` 显示“已归档”，仍可接收交接。用 `init` 恢复后按需重建。清理不修改原件、共享区、展示目录或交付历史。详见[工作区归档规则](wf-agent-workflow/references/cleanup.md)。

---

## 项目目录结构

工作流启用后会在项目根目录准备以下结构（按需生成内部子目录）：

```text
<项目根目录>/
├── <你的原始资料或 Git 仓库>                         # 除授权修改的仓库外默认只读
├── .wf_workspace/
│   └── <Agent 名>/                                   # 各身份独立私有工作区（草稿、脚本、私有克隆）
│       ├── .wf-archived.md                           # 成功清理后记录归档状态与重建步骤
│       ├── .wf-clean-lock/                           # 清理期间的独占锁
│       └── .memory/
│           ├── log/                                  # YYYYMMDD-HHmmss_<会话标识>_<会话简题>.md
│           ├── decision/<分类>/                      # 1–2 层动态分类，YYYYMMDD-HHmmss_<类型>_<标题>.md
│           └── mistake/                              # 修改教训（小项目平铺 / 大项目镜像源路径）
├── .wf_output/                                       # 纯展示交付物，可随时取走或删除
│   └── <首次提交时间>_<Agent名>_<交付物概括>/        # 单任务最新交付物（单文件也独立建夹）
├── .wf_archive/                                      # 与 .wf_output/ 同步输出的历史归档
│   ├── <首次提交时间>_<Agent名>_<交付物概括>/        # 与 .wf_output/ 同名的任务归档目录
│   │   └── <YYYYMMDD-HHmmss>/                        # 每次交付（首次与修订）的独立版本快照
│   └── .publish-lock/                                # 多 Agent 并发交付与归档发布锁
└── .wf_share/
    ├── <收件人>/<交接编号>/                          # 定向交接包（message.md + files/）
    ├── @all/<交接编号>/                              # 广播交接包
    ├── .memory/                                      # together / save 写入的项目共享记忆
    │   ├── decision/<分类>/
    │   ├── mistake/
    │   └── workflow/                                 # save / load 管理的可复用流程
    ├── .lock/<仓库路径SHA256>/                       # 多 Agent 协作仓库写锁
    └── .pull_request/<交接编号>/                     # 待审阅/合并的本地 Git 交接请求
```

---

## 安装与配置

### 第一步：安装 Skill 文件

将本仓库中的 [`wf-agent-workflow/`](wf-agent-workflow/) 目录复制到你使用的 Agent Harness 的技能目录。例如：

```text
~/.agents/skills/wf-agent-workflow/
├── SKILL.md
└── references/
    ├── cleanup.md
    ├── git.md
    └── memory.md
```

如果你会跨多个 Harness（如 Codex、Claude Code、Antigravity 等）接手同一项目，请确保每个工具都能读取到同一份 `wf-agent-workflow/` Skill。

### 第二步：添加新聊天启动规则

将下面这段规则合并进你的 Harness **每次新聊天都会读取**的全局用户指令文件（例如 Codex 通常为 `~/.codex/AGENTS.md`；若启用了自定义主目录或全局覆盖文件，请写入实际生效的文件）：

> 每轮先检查本聊天是否已执行 `wf-agent-workflow ignore`。若已退出，同条消息及后续任务均按普通方式处理，直到用户显式执行 `init` 或 `create` 并成功启用。退出时仍可应用户要求只读执行 `list` 或 `help`。讨论或修改技能本身不会启用它。其他情况下，用户明确要求使用工作流或新聊天工作根目录直属的 `.wf_workspace/` 已存在时，读取 `wf-agent-workflow/SKILL.md`，否则按普通模式工作。先校验命令及所有点名的 Agent，再按技能规则决定是否启用和准备目录。仅未选身份的普通任务自动使用 `default`，不自动恢复已归档身份。查询、纠错和清理跳过常规建目录流程。

---

## 快速上手

### 多角色文件协作

```text
# 聊天 A 先建立配音工作区，作为收件人
wf-agent-workflow create 配音

# 聊天 B 新建剪辑师，交付并分享
wf-agent-workflow create 剪辑师
把根目录的分镜表改成三分钟版，交付 Excel。
wf-agent-workflow share 把三分钟版分镜表和对白时间点发给配音

# 聊天 C 接手已有的配音工作区并读取交接
wf-agent-workflow list
wf-agent-workflow init 配音
wf-agent-workflow update

# 工作结束后清理配音工作区，下一次用 init 恢复
wf-agent-workflow clean
wf-agent-workflow init 配音
```

如果剪辑师要把分镜同时发给「配音」和「灯光」，但灯光还没有工作区，`share` 会列出缺失的「灯光」，两人都不会收到包。可在另一个聊天中执行 `wf-agent-workflow create 灯光`，再由剪辑师重新发送。若在同一聊天创建，先用 `wf-agent-workflow init 剪辑师` 切回发送者。

### 记忆共享模式与流程复用

```text
# 切换为共享写入模式：本聊天接下来的决定与教训直接写入 .wf_share/.memory/（不复制私有区既有记录）
wf-agent-workflow together

# 需要切回默认私有写入模式时
wf-agent-workflow separate

# 总结并保存本次对话中的工作流程，供后续聊天复用
wf-agent-workflow save 配音交接
wf-agent-workflow load 配音交接
```

### Git 仓库协作

```text
# 首次新建 Skill Maker。以后用 init Skill Maker 接手
wf-agent-workflow create Skill Maker
# 默认在本地身份分支 Skill-Maker 提交，并在 .wf_share/.pull_request/ 生成交接单
修复记忆规范中的路径边界问题。

# 开启本聊天的合并授权（整个会话持续有效，无需每轮重发）：完成后直接 squash 合入 main（自有远程同步推送 main）
wf-agent-workflow merge

# 或在另一个 Agent 的聊天中仅合并指定的一份本地交接单
wf-agent-workflow merge <交接编号>
```

### 退出工作流

```text
# 立即退出本聊天工作流，同条及后续消息均按普通模式执行
wf-agent-workflow ignore
直接修改仓库并推送。
```

---

## 聊天命令速查

使用时在表中指令前加 `wf-agent-workflow`（例如 `wf-agent-workflow together`）。尖括号 `<>` 表示必填，方括号 `[]` 表示可省略。

| 指令（省略共同前缀） | 用途 |
| --- | --- |
| `create <Agent 名>` | 新建 Agent 并立即以该身份启用（包含 init） |
| `init <Agent 名>` | 只接手已有 Agent，可恢复已归档工作区 |
| `ignore` | 本聊天退出工作流 |
| `list` | 查看当前身份和已有 Agent |
| `watch` | 本聊天可只读查阅其他 Agent 工作区 |
| `share <内容和收件人>` | 向已有 Agent 或全体发送交接 |
| `update` | 接收本人或全体的新交接 |
| `clean` | 清除当前 Agent 的临时文件和可重建产物，归档其工作区 |
| `cleanall` | 对本项目所有已有 Agent 的工作区逐一执行 clean |
| `together` | 开启共享记忆写入模式：本聊天接下来的决定与教训直接写入共享记忆 |
| `separate` | 切回默认私有记忆写入模式：本聊天接下来的决定与教训仅写入本身份私有记忆 |
| `save [流程名]` | 从本次对话总结并保存用户要求的流程，省略名字时自动命名 |
| `load <流程名>` | 载入已保存的流程，供当前聊天使用 |
| `merge [交接编号]` | 开启本聊天的合并授权，或合并用户指定的一份本地交接 |
| `help` | 显示这份速查 |

---

## 仓库结构与详细规范

- [`wf-agent-workflow/SKILL.md`](wf-agent-workflow/SKILL.md) — 工作流主规范（状态判定、目录边界、交付归档、共享收发、`list` 等）
- [`wf-agent-workflow/references/cleanup.md`](wf-agent-workflow/references/cleanup.md) — 工作区清理范围、归档标记与恢复
- [`wf-agent-workflow/references/memory.md`](wf-agent-workflow/references/memory.md) — 对话日志、决策分类与类型、教训布局、`together` / `separate` 与 `save` / `load` 细则
- [`wf-agent-workflow/references/git.md`](wf-agent-workflow/references/git.md) — 本地身份分支命名、仓库写锁、合并交接与自有远程 / fork 协作规范
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — 贡献指南与文档同步维护约定
- [`LICENSE`](LICENSE) — MIT 开源协议

---

## 维护与贡献

欢迎提交 Issue 或 Pull Request 完善规则与跨工具体验，请先阅读 [贡献指南](CONTRIBUTING.md)。

**同步维护约定**：后续对 `wf-agent-workflow/` 内技能规范的任何修改（命令、目录结构、记忆或 Git 规则等），都必须同步更新本 `README.md` 及相关公开文档，确保仓库展示与技能行为始终一致。

本项目基于 [MIT License](LICENSE) 开源。
