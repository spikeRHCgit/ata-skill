---
name: ata
description: "Cross-agent master/worker protocol. The master works with the user, writes task cards and reviews results; workers, often other tools or cheaper models, each execute one task card and report in a separate file alongside it. Use when the user enables ata, says you are the ata master or worker (e.g. 「你是 ata 的 worker。读取 docs/tasks/T-###/T-###.md 并执行。」), asks you to execute a task card under docs/tasks/, or wants one agent to plan and another to implement."
---

# aTa

aTa 是跨 agent 的协作协议。参与项目的 agent 分为两个角色，通常运行在不同的工具或模型上：

- `master` 与用户对齐方向，管理计划与分工，按证据判断交付结果。
- `worker` 在任务卡约定的范围内独立完成工作，在同目录另交报告。

委托工作以任务卡和独立报告交接。默认由用户转交给外部独立 Agent，自动派发须有明确授权。只有用户能决定启用内置 subagent。任务卡只能转达用户的明确授权，自动派发权限也不包含这一授权。

## 1. 确认身份

- 用户指明了你是 `master` 或 `worker`，按指明的身份工作。
- 都没有，问用户：「这次我是 ata 的 master 还是 worker？」不要根据项目里有哪些文档自己判断。

## 2. 读取角色卡

确认身份后，读取对应的角色卡。路径相对于 ata skill 的根目录，也就是本文件所在的目录。

- `master` 读取 `references/master.md`。
- `worker` 读取 `references/worker.md`。

角色卡要完整读完，也只允许读取自己的角色卡，并严格遵循角色卡的指导和规定，之后还要读哪些文件，由角色卡指明。
