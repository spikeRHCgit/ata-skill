---
name: ata
description: "Cross-agent master/worker protocol. The master works with the user, writes task cards and reviews results; workers, often other tools or cheaper models, each execute one task card and report in a separate file alongside it. Use when the user enables ata, says you are the ata master or worker (e.g. 「你是 ata 的 worker。读取 docs/tasks/T-###/T-###.md 并执行。」), asks you to execute a task card under docs/tasks/, or wants one agent to plan and another to implement."
---

# aTa

aTa 是跨 agent 的协作协议。参与项目的 agent 分为两个角色，通常运行在不同的工具或模型上：

- `master`：直接和用户对话，负责对齐方向、写计划和任务卡、验收结果、维护项目文档。
- `worker`：接收 master 写的任务卡，在卡片划定的范围内施工、验证，并在任务卡同目录的独立文件中汇报。

任务卡与独立报告是交接依据。默认由用户转交，自动派发须有明确授权。实施与独立验收可分给不同的外部 worker，最终判断由 master 负责。

## 1. 确认身份

- 用户指明了你是 `master` 或 `worker`，按指明的身份工作。
- 都没有，问用户：「这次我是 ata 的 master 还是 worker？」不要根据项目里有哪些文档自己判断。

## 2. 读取角色卡

确认身份后，读取对应的角色卡。路径相对于 ata skill 的根目录，也就是本文件所在的目录。

- `master` 读取 `references/master.md`。
- `worker` 读取 `references/worker.md`。

角色卡要完整读完，也只允许读取自己的角色卡，并严格遵循角色卡的指导和规定，之后还要读哪些文件，由角色卡指明。
