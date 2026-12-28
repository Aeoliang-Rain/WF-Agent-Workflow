# 贡献指南

欢迎为 **WF Agent Workflow** 提交问题反馈、文档改进与规范完善。本项目是一份由 Agent 执行的纯文件协作 Skill，不依赖特定模型或终端 CLI。

## 同步维护约定（重要）

**凡修改 `wf-agent-workflow/` 下的技能规范（`SKILL.md`、`references/memory.md`、`references/git.md` 等），必须同步检查并更新仓库中的 `README.md` 及相关公开文档。**

需要核对一致的项包括：
- 聊天命令速查表与命令语义，特别是新建、接手、缺失身份和多人交接的处理
- 涉及 Swarm 时，用独立样例验证开关、跨任务分工、无委派能力的处理、复核与返修。检查正式身份与长期子代理目录隔离，复用时不抢占其他任务，清理不删除成员的工作和记忆
- 验证只有简单子任务可以换模型，难度升高后能切回主对话模型。中等到困难的任务只调整推理强度，最难任务的模型和推理强度均与主对话一致
- 涉及清理时，在隔离样例中核对 `clear`、`clean` 和 `cleanall` 的区别、占用跳过、混合目录保留项、受保护工作副本、可重建克隆与本地独有提交以及清理后继续工作的能力
- 项目目录结构与文件命名规则（如日志、决定、教训、当前交付物、仓库锁等）
- 本地身份分支、合并授权与远程发布说明
- 安装说明与新聊天启动规则片段
- 文档间的相对路径链接

## 设计原则

- **精炼与分层披露**：`wf-agent-workflow/SKILL.md` 聚焦高频核心规则，专项细节下沉到 `wf-agent-workflow/references/`，避免提示词膨胀。
- **跨 Harness、跨模型中立**：规则只依赖文件系统与常规 Git 能力，协作按宿主能力委派，不绑定某一家模型、客户端或专有脚本。
- 发布时核对**版本与兼容性**，同步检查 [version.json](wf-agent-workflow/version.json)。从格式 1 起，变更磁盘格式需增加格式号，并在[迁移说明](wf-agent-workflow/references/migrations.md)追加逐版迁移、验证与回滚方法。无版本项目原样保留。
- **默认无侵入**：普通目录未初始化时不自动接管，且随时可通过 `wf-agent-workflow ignore` 彻底退出。

## 提交与 Pull Request

1. 提交信息请遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)（例如 `feat(memory): ...`、`fix(workflow): ...`、`docs(readme): ...`）。
2. 每个 PR 尽量聚焦单一主题，在说明中写清改动原因、影响范围以及验证方式。
3. 若你使用 `wf-agent-workflow` 本身参与本仓库协作，请按 [仓库协作规则](wf-agent-workflow/references/git.md) 在以工作流身份命名的本地分支上开发，切勿将本地身份分支推送到远端。
4. 合并前请确认 PR 模板中的检查清单已全部完成。
