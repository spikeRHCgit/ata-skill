# ata-skill

`aTa` 是一套跨 Agent 协作协议与配套文档 Skill 套件，将参与项目的 Agent 分为两种角色：

- **master**：直接与用户对话，负责方向对齐、计划、任务拆分、派发、按证据验收、Git 管理与文档维护。
- **worker**：在任务卡划定的写入范围内施工、验证，并在同目录独立汇报文件中交付可审计的机器证据。

这套多 Skill 结构把核心协议、阶段工作流、项目文档体系和通用能力解耦，支持按需组合安装。

## 当前状态

v0.3 多 Skill 套件初步收口，进入真实项目实战验证阶段；后续依据实际运行反馈持续迭代。

## 套件结构

```text
ata-skill/
├── ata/                  # 核心协议入口：master / worker 角色卡及按需运行态参考（status / task-card / task-review / lessons）
├── ata-init/             # 工作流：项目初始化与已有项目接入
├── ata-planning/         # 工作流：主线规划与方案拍板
├── ata-execution/        # 工作流：拆卡派发、验收返工与主线收口
├── ata-documents/        # 项目长效文档路由与写法（PROJECT_PLAN / ADR / module_map 及通用文档衔接）
├── to-plan/              # 通用能力：编写独立可执行的工作计划
├── to-spec/              # 通用能力：编写代码项目开发规范（工程护栏与代码标准）
├── scratchpad/           # 通用能力：轻量工作速记本的记录、整理与归档
├── agents-md/            # 通用能力：编写与维护 AGENTS.md
├── readme/               # 通用能力：编写与维护 README.md
├── docs/                 # 维护过程与设计记录（不随 skills CLI 分发）
├── README.md
└── LICENSE
```

## 安装

通过 [`skills`](https://github.com/vercel-labs/skills) CLI 从 GitHub 安装。先查看全部可安装 Skill（不修改本机）：

```powershell
npx skills@latest add spikeRHCgit/ata-skill --list
```

安装整套 Skill：

```powershell
npx skills@latest add spikeRHCgit/ata-skill
```

按角色或需要选择性安装（示例）：

```powershell
# master 完整套件
npx skills@latest add spikeRHCgit/ata-skill -s ata,ata-init,ata-planning,ata-execution,ata-documents,to-plan,to-spec,scratchpad,agents-md,readme

# worker 最小安装（如需编写项目文档，可额外加装 ata-documents / readme）
npx skills@latest add spikeRHCgit/ata-skill -s ata
```

## 使用

启用 `ata` 时明确告诉 Agent 它的身份：

- **master**：例如「你是 ata 的 master」，它会读取 [`ata/references/master.md`](ata/references/master.md) 并按 `docs/STATUS.md` 路由到对应工作流。
- **worker**：master 派工时会给出转手指令，例如「你是 ata 的 worker。读取 `docs/tasks/T-001/T-001.md` 并执行。」，把它发给 worker 所在的 Agent，它会读取 [`ata/references/worker.md`](ata/references/worker.md) 与对应任务卡。

身份未指明时，Agent 会先确认：「这次我是 ata 的 master 还是 worker？」

## 如何安排一次交付

master 先写出一条能试用的路径和关键反例。实施 worker 用最小的定向验证证明行为，报告中留下版本、变更、证据和限制。复杂交互先看代表性画面，规则变更优先用改前失败、改后通过的同一检查。

存在账号隔离、数据丢失等风险时，可由另一位外部 worker 按原标准独立验收。用例可以提前准备，执行时核准同一交付版本。master 复核后区分实施缺陷、证据缺口和中断续作，只处理缺口。使用方法见[任务卡](ata/references/task-card.md)和[审查规则](ata/references/task-review.md)。

## 更新

```powershell
# 更新指定 skill（全局安装时加 -g）
npx skills@latest update ata ata-init ata-planning ata-execution ata-documents to-plan to-spec scratchpad agents-md readme
```

## 许可证

本项目采用 [MIT License](LICENSE)。你可以自由使用、复制、修改、发布和再授权本项目，但必须保留原始版权与许可声明。
