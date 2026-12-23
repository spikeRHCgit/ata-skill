# aTa

aTa 是一套供多个 Agent 协作开发的 Skill。你和 master 确定目标与授权范围，master 安排工作、核对证据并负责最终判断。具体开发默认委托给外部独立 worker，master 也可以直接制作原型、排查关键问题或处理小修复。

## 开始使用

在项目工作区启用 `ata`，说明当前身份和希望推进到哪里。

> 启用 ata，担任 master。接手当前项目，先核对现场与当前阶段，简要说明下一步。

master 按项目入口、有效计划、当前状态与实际产物判断当前目标与工作安排。只需讨论时可以要求只读。首次接入已有项目会先核对原有文档、在途任务与工作区改动。

默认由用户把 master 给出的指令转交给另一个独立 Agent。下面以首轮任务为例。

> 启用 ata，担任 worker。读取 docs/tasks/T-001/T-001.md，在授权范围内完成任务并提交卡片指定的报告。

收到结果后让 master 验收。需要再次委托时，转交原卡和包含本轮要求的最新审查。自动派发和内置 subagent 分别需要用户明确授权。用户可临时调整当前流程，也可明确授权 master 在给定范围内自行编排。原有操作权限和验收责任继续有效。

## 安装与更新

使用本地开发版时，从所需分支的工作目录复制下表中的 Skill 目录到 Agent 识别的同一个 skills 根目录，保留目录名、`SKILL.md` 和 `references/`。更新前先核对版本差异与本地定制，按授权同步同一版本；无法安全处理的差异先说明，不默认创建备份。已运行的会话可重新读取入口与角色卡，或开启新会话。

| 用途 | 目录 |
|---|---|
| 核心协议与交接 | [ata](ata/SKILL.md) |
| master 动态工作流 | [ata-init](ata-init/SKILL.md)、[ata-planning](ata-planning/SKILL.md)、[ata-execution](ata-execution/SKILL.md) |
| 文档生命周期与资料归属 | [ata-documents](ata-documents/SKILL.md) |
| 通用写作工具 | [to-plan](to-plan/SKILL.md)、[to-spec](to-spec/SKILL.md)、[scratchpad](scratchpad/SKILL.md)、[idea-book](idea-book/SKILL.md)、[agents-md](agents-md/SKILL.md)、[readme](readme/SKILL.md) |

master 推荐安装全套。只执行任务的 worker 可以只装 `ata`，由 master 随卡提供报告文档头及其他必需指导。经常维护项目文档时建议配齐相关 Skill。仓库根目录的 `docs/` 仅供维护者参考。

也可用 [skills CLI](https://github.com/vercel-labs/skills) 从 GitHub 获取远端版本。远端安装和更新不包含仅保存在本地分支的改动。使用本地开发版期间，请避免用远端更新覆盖本地文件。

```powershell
npx skills@latest add spikeRHCgit/ata-skill --list
npx skills@latest add spikeRHCgit/ata-skill

# 只安装核心协议
npx skills@latest add spikeRHCgit/ata-skill -s ata

# 更新通过 CLI 安装的远端版本
npx skills@latest update ata ata-init ata-planning ata-execution ata-documents to-plan to-spec scratchpad idea-book agents-md readme
```

## 如何确认交接有效

1. **恢复现场**: 新会话从项目入口和 [STATUS](ata/references/status.md) 能识别当前目标、有效授权、阻塞与下一步。既有状态文件可沿用原表述。
2. **交付与审查**: 新任务按[任务卡](ata/references/task-card.md)指定路径提交报告。需要补证时，master 按[审查指南](ata/references/task-review.md)在 `review-01.md` 中指明缺口、范围及下一份报告路径。保留既有任务的原路径。
3. **试用与反馈**: 主路径可安全试用后，master 按约定提供版本和观察点，等待期间只推进已授权且独立的工作。具体边界见[执行流程](ata-execution/SKILL.md#交付试用与等待反馈)。

## 维护入口

[master 角色卡](ata/references/master.md) · [worker 角色卡](ata/references/worker.md) · [项目经验](ata/references/lessons.md) · [MIT 许可证](LICENSE)
