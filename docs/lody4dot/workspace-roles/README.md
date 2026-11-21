# 工作区角色设计与落地记录

本目录保存用户已接受的角色设计源；设计、提议卡、用户Save、字段回读和实际运行分别验收。当前资料见[V2.2方案](v2.2/TEAM-PLAN-V2.md)、[中立角色定义](v2.2/roles-v2.json)、[执行合同与演练设计](v2.2/OPERATING-CONTRACT-AND-DRYRUNS.md)、[复核轨迹](v2.2/REVIEW-TRACE.md)。

可编辑的随包派生库已归入[roles/index.json](../../../skill/lody4dot/references/roles/index.json)，按[使用与维护](../../../skill/lody4dot/references/workspace-roles.md#按需读取角色库)精确读取和组装；职责正文只在该处维护，V2.2继续作为不改字节的历史来源。[设计与辩证取舍](library-design.md)说明两层边界，部署回执不并入定义。

Herdr 归档前的 Worker 和角色定义见 [Herdr Worker／角色库固定版本](https://github.com/CF-FE/herdr-4-codexcloud/blob/c2d88bdb12d3ff9638e00c433f7b0f457d5c7593/docs/worker-library/README.md)（2026-11-03 已发布至 main，各执行端采用另验）；[来源与接收边界](https://github.com/CF-FE/herdr-4-codexcloud/blob/main/docs/organization-collaboration/README.md)已在核实的远端版本中保留。接收方独立维护，本页只作导航，不复制正文或自动同步；本目录的 Lody 来源、在途绑定与历史部署证据仍保留原范围。

云端Dot总负责、项目负责人治理需求及按节点开启并行，见[组织协作skill方案与图解](../project-coordination.md)。独立组织skill已承接通用协议；当前汇报关系与专业角色库分开。专业库1.1.1保留旧G8导航ID与凡人owner适配，并对齐三值检查结论和任务绑定的汇报路径；源码迁移不等于已保存Role或任职关系已更新。

V2.2历史部署规划为G8总协调、mac-work六项共享职责、win-work唯一项目负责人及三个按任务加载的制作职责模板。11份定义不等于11个Agent；当时只对六项共享Role准备保存流程，项目模板不另建常驻Agent。该规划不证明当前任命或运行绑定；实际部署见[部署状态](deployment-status.md)，后续组织接入及负责人缺口见[组织回执核对](../validation.md#2026-10-27组织skill接入回执核对)，当前任职以有效关系记录为准。

公子确认角色按**工作区共享级**与**项目级**组织。共享定义维护稳定职责及按需技能，项目定义维护项目owner、领域任务和验收差异；运行时绑定与Save/回读仍由下方部署记录保存。现有V2.2为已接受历史快照，不因角色库维护建议改写原定义或宣称已新增远端Role。

角色模型建议顺序为sol、Kimi、DeepSeek 4.1，强度保留为角色建议意图。用户已决定创建使用平台默认，后续人工修改；不得报告建议已经参数化或因此改造运行配置。机器、模型、工具和权限按实际任务重新发现，配置名称与显示标签不证明后端映射。`work-win`为历史名称，当前同machine ID名为`win-work`；历史审计不机械改写。

本用户工作区当前的新会话选择见[执行规范](execution-policy.md)；V2.2设计源保留审阅时点内容，角色创建采用默认不等于新会话应沿用历史Agent配置。通用并行与验收规则在[随包协作参考](../../../skill/lody4dot/references/collaboration.md#并行在办任务)维护。

发布规则见[随包角色说明](../../../skill/lody4dot/references/workspace-roles.md)和[配置参考](../../../skill/lody4dot/references/configuration.md)。原视觉Role若已保存应同ID更新，不复制创建；其余项目先查重。卡片生成仍需用户Save，默认private不等于工作区全员可见。提示词不包含常设清理授权，任何有副作用操作核对当前任务有效授权。

## 来源与当前状态

- V2.1四份源文件经内部文本交接，角色JSON按10段解码拼接并核整文件SHA；发布前统一修正权限边界，旧授权段不写入候选或待发布提示词。随后仅对辩证岗位及对应流程应用V2.2双方向增量，当前源身份见[SOURCE-MANIFEST](v2.2/SOURCE-MANIFEST.json)。
- [部署状态](deployment-status.md)单独记录实际结果，不改写源文件中的审阅时点状态。真实业务回执保存在本任务私密证据中，不把工作分支提交当作环境模板、Role保存或生产完成。
- 复核轨迹里的`/workspace/shared/...`是制稿执行器来源路径；`independent-review.md`、`build.py`、`manifest.json`未随本次四文件交付。保留原引用作为历史说明，不补造同名文件，不把它们作为当前运行依赖或独立通过证据。
- 177源文件、原团队九件及两个skill的初始导入有Agent收据；本端只做收据一致性检查，未取得全部源文件和七份当前文档的独立字节回读。Qwen五项未解析引用尚缺具体上下文，不称生产就绪。
- 先前团队补丁发送结果仍UNKNOWN；完整可见历史与队列未观察到该消息，不等于证明写入前失败。新版本交付不重发旧消息、不覆盖未知基线，也不抹掉该记录。

后续只在有效授权及当前真实目标明确时派单。配置角色不授权制作、部署、安装模型、复制凭据或扩大访问权限。
