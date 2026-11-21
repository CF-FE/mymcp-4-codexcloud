# mymcp-4-codexcloud

面向 **Codex Cloud 与云端 Dot** 的 MCP、skills 和插件集合，提供组织协作、Lody 旧路线资料及云环境准备能力。

Dot 及项目负责人以 [Multica 项目看板](https://github.com/CF-FE/multica-4-dot/blob/main/skills/workspace-coordination/SKILL.md)交办、跟进和验收。Task Mailbox 的原单和回报由 [CF-FE/task-mailbox-mcp](https://github.com/CF-FE/task-mailbox-mcp)维护。Herdr 和 Lody 的旧会话、执行引用和未决状态保留为交接证据。平台其他创建入口见[创建方式对照](docs/lody4dot/product-collaboration-reference.md#codex-cloud-与-work-cloud-的创建方式对照)。

## 从这里开始

| 要做什么 | 入口 |
| --- | --- |
| 明确岗位、汇报、任务分配与验收 | [组织协作 skill](skill/organization-collaboration/SKILL.md) · [接入说明](docs/organization-collaboration/README.md) |
| 按当前路线承接新任务 | [Multica 协作入口](https://github.com/CF-FE/multica-4-dot/blob/main/skills/workspace-coordination/SKILL.md) · [Task Mailbox](https://github.com/CF-FE/task-mailbox-mcp) |
| 归档项目资产、区分原件／副本及恢复证据 | [资产归档指引](skill/organization-collaboration/references/asset-archiving.md) · [迭代与采用范围](docs/organization-collaboration/asset-archiving.md) |
| 查 Lody 旧路线、收尾与交接责任 | [Lody skill](skill/lody4dot/SKILL.md) · [历史文档索引](docs/lody4dot/README.md) · [逐任务交接边界](https://github.com/CF-FE/herdr-4-codexcloud/blob/742ab342355b32b70e2bac5ab8cc64290d56e23b/docs/organization-collaboration/README.md#退出与运行交接待办的责任) |
| 查专业角色定义历史与来源 | [角色来源与导航](docs/lody4dot/workspace-roles/README.md) · [Herdr 历史 Worker／角色库](https://github.com/CF-FE/herdr-4-codexcloud/blob/c2d88bdb12d3ff9638e00c433f7b0f457d5c7593/docs/worker-library/README.md)（固定版本已发布；各执行端采用另验） |
| 准备云环境、构建或分发插件 | [lody4dot 分发](plugin/lody4dot/README.md) · [新任务验收](docs/lody4dot/fresh-task-acceptance.md) |
| 查看已导入的 Gitee MCP | [源码与运行说明](mcp/gitee/README.md) |

## 当前状态

下列版本与回执保留本仓既有采用范围。任务现状沿 [Multica 项目看板及关联任务](https://github.com/CF-FE/multica-4-dot/blob/main/skills/workspace-coordination/SKILL.md)读取，原件回程由[信箱回执](https://github.com/CF-FE/task-mailbox-mcp/blob/main/docs/verification.md)取证。

- **云端已验入口：**已取得 Dot 自身云端固定 `a9d287c` 的源码同步与组织 **1.5.2** 增量读取[回执](docs/organization-collaboration/validation.md#152云端dot本地同步与增量读取回执)（组合源码 **0.9.3**），采用限当前 Dot 后续获准协调。三个已定位旧目录保持原状，更早未定位目录仍未定位；在途任务未重建、重派或迁移绑定。原生发现、真实通道可达及业务效果仍未验。[1.5.1旧回执](docs/organization-collaboration/validation.md#151云端dot本地同步与增量读取回执)、[0.9.1旧回执](docs/lody4dot/validation.md#2026-10-29云端dot的091同步与增量读取)保留原范围。
- **源码与分发：**PR #11已合入main，组合源码 **0.9.3**、组织协议 **1.5.2** 补充[派发时的可达汇报约定](skill/organization-collaboration/references/context-and-reporting.md#派发时约定可达汇报)；保留1.5.1的[403等局部阻塞分流](skill/organization-collaboration/references/planning-and-progress.md#403等局部阻塞的独立会话分流)，见[1.5.1范围与证据](docs/organization-collaboration/validation.md#151阻塞分流说明补丁)。保留[Lody长会话接续](skill/lody4dot/references/sessions.md#长会话接续与额度单位)、[项目资产归档](docs/organization-collaboration/asset-archiving.md)和[并行交付](docs/organization-collaboration/parallel-delivery.md)。该发布中的岗位定义与专业库沿用原版本；源码读取不等于分发包安装，项目阈值、实际加载与在途采用仍各自取证。
- **Gitee MCP：**已完成源码与资料导入；服务依赖安装、认证连接和实际运行未在本仓库验证。
- **正式任务管理。** 各岗位以 Multica 看板及关联任务为准。GitHub Projects 看板入口与操作 Skill 自 2026-11-21 起退役。已有看板和回执保留为历史。[历史接入记录](docs/github-projects-operations/README.md)。

## 协作与操作流程

项目负责人作业务决定和最终验收，当前记录写者登记并回读，流程审计者核对遗漏与整改；参与者从 Multica 看板及关联证据取得当前状态。图表示职责与调用路线，不表示已部署自动路由或已完成权限隔离。

![看板统一入口与流程审计](docs/organization-collaboration/diagrams/traceability-and-audit.svg)

[协作图源](docs/organization-collaboration/diagrams/traceability-and-audit.mmd) · [组织方案](docs/lody4dot/project-coordination.md) · [本轮验证与接入](docs/organization-collaboration/validation.md)

## 目录与开发

| 目录 | 职责 |
| --- | --- |
| [mcp/](mcp/README.md) | MCP 服务源码、依赖和运行说明 |
| [skill/](skill/README.md) | 技能唯一源码及完整随附资源 |
| [plugin/](plugin/README.md) | 组合、构建与分发定义 |

MCP 与 skill 提供能力，plugin 负责组合分发；生成物中的副本不单独维护。新增能力先读 [AGENTS.md](AGENTS.md)、目标目录说明及[架构与文档归档约定](docs/architecture.md)。

在仓库根执行，检查仅依赖 Python 3.10+ 标准库：

```bash
python3 scripts/check_repository.py
python3 -m unittest discover -s tests -v
```

本仓库没有需要统一启动的公共服务；各 MCP 按自己的说明运行。lody4dot 受管 runtime 仅支持 Linux，其他宿主的工具、安装和加载能力按[支持矩阵](docs/lody4dot/support-matrix.md)分别核验。

结构检查、文件可读、实际技能读取、MCP 调用和业务验收是不同证据层级。凭证使用目标环境的安全配置，不提交凭证、依赖缓存或构建包。

## 深入阅读

- [环境、会话与权限边界](docs/lody4dot/environment-model.md) · [多宿主方案](docs/lody4dot/collaboration-development.md) · [任务卡](docs/lody4dot/collaboration-tasks.md)
- [产品协作参考](docs/lody4dot/product-collaboration-reference.md) · [云端任务交接](docs/lody4dot/space-cloud-handoff.md)
- [Lody 历史验证与已知缺口](docs/lody4dot/validation.md) · [Projects 双端报告与技能验收](docs/github-projects-operations/validation.md)
