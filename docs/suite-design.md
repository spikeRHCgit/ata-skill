# ata 套件化设计（v0.3 草案）

> 状态：**历史设计草案（已归档参考，非现行套件入口）**。
> 本稿保留早期的套件命名与职责设想，其中 `ata-ad-hoc`、`docs-review`、`code-spec` 及部分互不调用设想已被后续版本演进取代。现行套件清单、协作入口与文档规则请以 [README.md](../README.md) 及各 Skill 正文为准。
> 位置：仓库根 `docs/`，不进入任何 skill 目录，不随安装分发。
> 依据：`TEMP_skill-design-guide.md`、2026-10-27 讨论记录、当前 `SKILL.md`、`references/`、`workflows/`。

## 1. 目标与非目标

### 1.1 目标

- 把 aTa 从单个 skill 拆成可独立安装、独立维护的套件。
- 每个 skill 只承担一个清晰职责；master 加载了哪个 skill，在对话中可见。
- 显式加载优先：除两个入口外，所有能力默认不自动触发。
- 解决 master 漏读必读文件、用户难以察觉的问题。
- 保留跨 agent 兼容：master（Codex）与 worker（pi 或其他）可分别安装。

### 1.2 非目标

- 不把每份文档写法拆成一个 skill。
- 不让 workflow 在非 ata 项目自动触发。
- 不拆 `ata-master` / `ata-core`；`ata` 兼 master 与共享协议。
- 不引入内置 subagent 作为 worker。
- 本阶段不改项目文档的具体内容，只搬移、重组和补边界。

## 2. 套件清单（第一批 10 个）

| # | skill | 类型 | 放什么 | 加载方式 |
|---|---|---|---|---|
| 1 | `ata` | master 入口 | master 职责与边界、共享协议、套件清单、STATUS→workflow 路由 | 隐式 |
| 2 | `ata-worker` | worker 入口 | worker 边界、施工、汇报、返工、恢复 | 隐式（描述极窄） |
| 3 | `ata-docs` | 参考 | 文档总览 + 10 份写法，按文档路由 | 显式 |
| 4 | `ata-init` | 阶段 | 初始化 | 显式 |
| 5 | `ata-planning` | 阶段 | 主线规划 | 显式 |
| 6 | `ata-execution` | 阶段 | 派卡、验收、返工、收口 | 显式 |
| 7 | `ata-ad-hoc` | 阶段 | 计划外工作、计划变更、主线切换 | 显式 |
| 8 | `docs-review` | 通用能力 | 文档审查（默认只读） | 显式 |
| 9 | `to-plan` | 通用能力 | 把已商定任务写成计划文档 | 显式 |
| 10 | `code-spec` | 通用能力 | 代码规范文档的建立与维护 | 显式 |

### 2.1 为什么 `ata` 兼 master

`ata` 是身份入口和共享协议的唯一归属。再拆 `ata-master` 会多一次加载，并需要为共享协议再找一个家；worker 是唯一真正需要独立会话的角色，所以 `ata` + `ata-worker` 已经完成角色隔离。

### 2.2 为什么第一批包含三个通用 skill

`docs-review`、`to-plan`、`code-spec` 是能脱离 ata 独立成立的能力。它们不放在 `ata-` 前缀下，也不依赖 ata 身份。把它们放进第一批，是为了尽早验证“ata 套件”和“通用能力”的边界。

## 3. 启动与可见加载

### 3.1 唯一隐式入口

- `ata`：description 只匹配 ata master / ata 协议，不匹配泛化的“项目管理”“写计划”。
- `ata-worker`：description 只匹配转手的话，例如“你是 ata 的 worker，读取 `docs/tasks/T-###/T-###.md` 并执行”。
- 其余 8 个 skill 全部显式：`ata-docs`、4 个 workflow、3 个通用 skill。

### 3.2 阶段回执

master 每次进入阶段，必须输出一行回执：

```text
▸ ata-planning | 主线：M3 | STATUS 已核对 | 计划：docs/M3_plan.md | 已加载：ata, ata-docs, ata-planning
```

阶段结束时输出：

```text
▸ ata-planning 完成 | 下一步：ata-execution | STATUS 已更新
```

回执不是装饰，是用户判断 master 是否真的加载了 skill 的依据。master 没有输出回执就开始改文件时，用户应视为该阶段尚未开始，立即打断并追问加载了哪个 workflow。

### 3.3 阶段 gate

每个 workflow 的第一步固定为：

1. 确认 `ata` 已在上下文中；不在就停下，请用户先启用 `ata`。
2. 依赖的 `ata-docs` 读取失败时停下，请用户补装，不用记忆重建写法。
3. 按下面的 gate 核对项目状态；不匹配时停下，由用户决定。

| workflow | gate |
|---|---|
| `ata-init` | `docs/STATUS.md` 不存在，或第一行包含「初始化」 |
| `ata-planning` | `docs/STATUS.md` 第一行包含「规划中」 |
| `ata-execution` | `docs/STATUS.md` 第一行包含「施工中」 |
| `ata-ad-hoc` | STATUS 存在且当前主线明确；可插入任意阶段，完成后回到原阶段 |

`ata-init` 是唯一允许 STATUS 不存在的 workflow；其他 workflow 在 STATUS 缺失时一律停下。

### 3.4 master 不能绕过 workflow

- `ata` 只放路由和边界，**不复述任何阶段的步骤**。
- 阶段步骤只存在于 workflow skill。master 不加载 workflow，就没有可执行的流程。
- 禁止凭记忆执行某个阶段；禁止在 workflow 文件缺失时自行补写步骤。
- 当前 agent 支持 skill 调用时，优先用 skill 调用；不支持时，显式读取对应 `SKILL.md`，并输出同样的回执。

### 3.5 压缩后恢复

- 扩展现有 `assets/codex-hooks.json`：上下文压缩后提醒重新加载 `ata` 和当前 workflow，并重新输出回执。
- Claude/pi 没有等价 hook 时，由 `ata` 的 preflight 和 workflow 的 gate 承担；压缩后第一次进入阶段必须重新核对 STATUS。

## 4. 依赖与单一事实来源

### 4.1 依赖关系

```text
ata
├── 按 STATUS 路由 → ata-init / ata-planning / ata-execution / ata-ad-hoc
├── 写/改文档时 → ata-docs
└── 需要代码规范时 → code-spec

ata-worker
└── 卡片要求时 → ata-docs / code-spec

ata-docs          （无依赖）
docs-review       （可选读取 ata-docs；没有则用通用标准）
to-plan           （无依赖）
code-spec         （无依赖）
```

### 4.2 共享协议只放一处

- 路径约定、用户命令优先级、事实层级、Git 权限、验收三档、文档归属、禁止内置 subagent 等共享规则，只写在 `ata/SKILL.md`。
- workflow 不复制这些规则，只写“`ata` 的边界与原则继续有效”；`ata` 不在上下文时，workflow 必须停下。
- `ata-worker` 自包含，只写 worker 需要的边界和路径约定，不继承 master 规则。
- `ata-docs` 自包含，只写文档写法和文档路径约定。

### 4.3 不是循环调用

`ata` 路由到 workflow，workflow 完成后把控制权交回 `ata`，这是 master 按 STATUS 编排的阶段状态机，不是 skill A 调用 skill B、B 又调用 A。禁止在 workflow 里反过来自动加载另一个 workflow。

### 4.4 跨 skill 路径

- 所有 skill 安装为兄弟目录，统一用 `../<skill>/...` 读取。
- 依赖方开头写“依赖检查”：读不到就停，要求用户安装；不静默降级。
- 项目任务卡只写“按 `ata-docs` 的 `<文档>` 写法”，不写死某个 agent 的绝对路径。
- `ata-worker` 负责把“按 ata-docs”解析成本 agent 技能目录下的兄弟路径。

## 5. 显式加载的落地

### 5.1 Codex

每个显式 skill 放 `agents/openai.yaml`：

```yaml
policy:
  allow_implicit_invocation: false
```

### 5.2 Claude / pi

每个显式 skill 的 `SKILL.md` frontmatter 放：

```yaml
disable-model-invocation: true
```

本机 `~/.codex/skills/handoff` 同时使用两者，且 `agents/` 目录会被 skills CLI 安装保留，可作为模板。

### 5.3 非 ata 项目的保护

- workflow 的 description 明确写“仅限 ata 项目、由 ata master 或用户显式加载”。
- workflow body 的 gate 检查 `docs/STATUS.md`；没有就停下。
- 用户明确要求在外围使用某个 workflow 时，先说明它不是 ata 项目，由用户确认后再降级执行。
- 说明：跨 agent 无法 100% 阻止模型直接读取一个已知路径；这里靠“不自动注入 + 路径只由 `ata` 提供 + gate 检查”三层防护，而不是依赖模型自觉。

## 6. 文档类 skill 的边界

### 6.1 `ata-docs`

- 只放 ata 文档体系的**写法指导**，不放审查流程。
- `SKILL.md` 放总览表：标准文档、按需文档、谁写、写法文件、何时读。
- `references/` 放每份文档的写法；第一批从 11 份减到 10 份，删除 `spec.md`。
- 写或改文档前必须读对应写法；禁止凭记忆写。
- master 和 worker 都显式加载；worker 通过兄弟路径读取。

### 6.2 `docs-review`

- 审查流程 + 通用审查标准，不是写法库。
- 审 ata 项目文档时，显式读取 `ata-docs` 对应写法文件的“检验”节；`ata-docs` 是 ata 文档标准的唯一来源，`docs-review` 不复制边界规则。
- 写法文件没有“检验”节时，用通用标准审查，并在报告中注明；迁移时补齐各写法文件的检验节（目前 `status.md` 缺这一节）。
- 找不到 `ata-docs` 时只用通用标准，并在报告中说明。
- 默认只读；报告写入项目 `docs/reviews/<YYYY-MM-DD>-<范围>.md`，调用方可覆盖路径；用户确认后才修改文档。
- 报告是过程产物，处理完后删除或归档，不进入 ata 标准文档集，避免变成第二套文档。
- 不自动触发；由用户显式启用。

### 6.3 `code-spec`

- 管代码规范文档：代码风格、架构组织、模块边界、测试与审查要求。
- 不管领域规格（界面、协议、文件格式）。
- `ata-docs` 删除 `spec.md`；ata 项目需要代码规范时安装 `code-spec`，并在 `AGENTS.md` 登记 `docs/code_spec.md`。
- 这修正 mica T-020：不再把“领域规格”当成“代码开发规范”。

### 6.4 `to-plan`

- 通用能力：给定已商定的任务，产出计划文档；不依赖 ata 身份、不碰 STATUS。
- 与 `ata-planning` 各自独立，互不调用。
- `ata` 项目内的主线规划只使用 `ata-planning` + `ata-docs/plan.md`；`to-plan` 不参与 ata 阶段。
- 两者 description 必须明确分开，避免“写个计划”触发错误。

## 7. 仓库布局与安装

### 7.1 目标布局

```text
aTa/
├── skills/
│   ├── ata/
│   │   ├── SKILL.md
│   │   ├── agents/openai.yaml
│   │   └── assets/codex-hooks.json
│   ├── ata-worker/SKILL.md
│   ├── ata-docs/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── ata-init/SKILL.md
│   ├── ata-planning/SKILL.md
│   ├── ata-execution/SKILL.md
│   ├── ata-ad-hoc/SKILL.md
│   ├── docs-review/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── to-plan/
│   │   ├── SKILL.md
│   │   └── references/
│   └── code-spec/
│       ├── SKILL.md
│       └── references/
├── docs/suite-design.md      # 不随安装分发
├── README.md
├── LICENSE
└── TEMP_skill-design-guide.md  # 重构结束后删除，不提交
```

- 迁移完成后删除根 `SKILL.md`、`references/`、`workflows/`，避免同一内容存在两份。
- `assets/codex-hooks.json` 随 `ata` 安装；README 说明如何复制到项目的 `.codex/hooks.json`。
- 设计文档放在仓库根 `docs/`，不进入 `skills/`。

### 7.2 安装矩阵

| 角色/用途 | 安装 |
|---|---|
| master 完整 | `ata`、`ata-docs`、4 个 workflow、`docs-review`、`to-plan`、`code-spec` |
| master 最小 | `ata`、`ata-docs`、4 个 workflow |
| worker 最小 | `ata-worker` |
| worker 写文档 | `ata-worker` + `ata-docs` |
| worker 维护代码规范 | `ata-worker` + `code-spec` |
| 只审文档 | `docs-review` |
| 只写计划 | `to-plan` |
| 只维护代码规范 | `code-spec` |

示例：

```powershell
npx skills@latest add spikeRHCgit/ata-skill -s ata,ata-worker,ata-docs,ata-init,ata-planning,ata-execution,ata-ad-hoc,docs-review,to-plan,code-spec
npx skills@latest update ata ata-worker ata-docs ata-init ata-planning ata-execution ata-ad-hoc docs-review to-plan code-spec
```

- `-s` 支持选择性安装；更新时必须更新同一组 skill，否则会出现版本漂移。
- README 必须同时给出“最小安装”和“完整安装”，并说明缺少依赖时的行为。

### 7.3 版本

- 同一仓库、同一 tag（建议 `v0.3.0`）发布第一批。
- ata 套件的每个 `SKILL.md` 在 `metadata` 里记 `ata_suite: 0.3.0`；通用 skill 记自己的 `version`。
- `ata` 的 preflight 显示套件版本；依赖 skill 缺失时直接停下，不尝试兼容旧版。
- 维护者用仓库根 `scripts/check-suite.mjs`（不随安装分发）检查 10 个 skill 的版本、路径和描述是否一致。

## 8. Spike：先验证分发假设

目标：不改任何正文，只确认多 skill 布局、选择性安装、更新和跨 skill 路径可用。

1. 在分支 `spike/skills-layout` 建 10 个空壳：每个只有 `SKILL.md`、必要的 `agents/openai.yaml` 和占位 description。
2. `npx skills add <repo> -l`：10 个都能被发现。
3. `-s ata,ata-planning`：只安装这两个；检查 `agents/openai.yaml` 是否保留。
4. 把根 `SKILL.md` 移到 `skills/ata/SKILL.md` 后，测试已安装用户能否 `update`；记录锁文件路径是否失效。
5. symlink 和 `--copy` 两种安装方式下，测试 `../ata-docs/references/...` 是否可达。
6. Codex：显式 skill 不出现在自动上下文；`$ata-planning` 可调用；`ata` 仍可隐式命中。
7. Claude/pi：`disable-model-invocation` 生效；显式命令可加载。
8. Windows 路径、CRLF、项目级安装（`.claude/skills` 等）各测一次。

退出标准：全部通过，或每个失败项都有明确绕法；然后才决定是“根 `ata` + 兄弟目录”还是“统一 `skills/`”。

## 9. 迁移步骤

1. 先处理当前未提交内容：`references/master.md`、`references/docs/scratchpad.md` 收口提交或 stash；`TEMP_skill-design-guide.md` 继续不提交。
2. 完成本文审查，冻结设计。
3. 执行第 8 节 spike，确定仓库布局。
4. 按目标布局搬移文件，先只放占位内容，跑一次链接和路径检查。
5. 实现 `ata`、`ata-worker`、`ata-docs`，用一个小项目手工走通 master/worker 两个角色。
6. 按 `init → planning → execution → ad-hoc` 顺序实现 workflow，每完成一个就测阶段切换和回执。
7. 实现 `docs-review`、`to-plan`、`code-spec`，分别单独安装测试。
8. 更新 README、安装矩阵、hook 模板；打 tag，写迁移说明。
9. 用一个真实项目做验收；删除 TEMP，归档设计文档。

## 10. 验收标准

- 10 个 skill 可单独安装、可整套安装；`-l`、`-s`、`update` 均正常。
- 只有 `ata` 和 `ata-worker` 会隐式触发；其余 8 个在非 ata 项目中不会自动注入。
- master 从 init 到 planning 到 execution 的每次阶段切换都有回执；gate 能拦住 STATUS 不匹配。
- 只装 `ata-worker` 的 worker 能独立执行任务卡；卡片要求 `ata-docs` 而 worker 没装时，明确停下并报告缺件。
- `docs-review` 只读，报告落在 `docs/reviews/`，未经用户确认不改文档。
- ata 文档标准只在 `ata-docs` 存一份；`docs-review` 不复制边界规则。
- `ata-docs` 不再有 `spec.md`；代码规范只由 `code-spec` 指导。
- 单个阶段加载的内容量不高于 v0.2；不出现按文档拆分的 11 个 skill。

## 11. 实施顺序

| 阶段 | 产出 | 验收 |
|---|---|---|
| M1 spike | 空壳套件 + 布局结论 | 第 8 节全部通过 |
| M2 骨架 | `skills/` 目录、依赖检查、回执模板 | 路径和安装可用 |
| M3 核心 | `ata`、`ata-worker`、`ata-docs` | master/worker 手工跑通 |
| M4 阶段 | 4 个 workflow | 阶段切换和 gate 正常 |
| M5 通用 | `docs-review`、`to-plan`、`code-spec` | 单独安装可用 |
| M6 收口 | README、hook、tag、迁移说明 | 第 10 节验收 |

## 12. 风险与未决

| 风险 | 影响 | 缓解 |
|---|---|---|
| `skills update` 在布局迁移后失效 | 已有用户无法升级 | spike 先测；必要时保留根 `ata` 兼容入口 |
| 跨 skill 相对路径在 symlink/copy 下不一致 | 依赖读取失败 | 依赖检查 + README 安装矩阵 + 两种安装方式实测 |
| 版本漂移 | 新旧规则混用 | 同一 tag；`ata` preflight 显示套件版本；更新同一组 skill |
| `to-plan` 与 `ata-planning` 触发语重叠 | 阶段被通用流程带走 | 两者都显式；description 明确“非 ata”和“ata 主线” |
| `docs-review` 与 `ata-docs` 标准重复 | 边界规则漂移 | 审查时读 `ata-docs` 的“检验”节，不复制 |
| 删除 `spec.md` 后旧引用断裂 | ata 文档出现死链 | 全局搜索 `spec.md`，迁移到 `code-spec` 或项目自定义 |
| master 直接读文件绕过 skill | 可见性失效 | 阶段步骤只放 workflow；回执；禁止静默读取 |
| 10 个 skill 维护成本 | 过度拆分复发 | 第一批封顶 10 个；不再按文档拆分 |

## 13. 决策记录（2026-10-27）

1. aTa 拆成套件；`ata` 兼 master 与共享协议，不设 `ata-master`。
2. 除 `ata`、`ata-worker` 外，所有 skill 显式加载；`ata-docs` 也显式。
3. 第一批 10 个：7 个 ata 内部 skill + `docs-review`、`to-plan`、`code-spec`。
4. workflow 在 ata 项目内由 master 显式读取；非 ata 项目只有用户能主动启用。
5. `docs-review` 默认只读，报告写 `docs/reviews/`，用户批准后才改文档。
6. `to-plan` 与 `ata-planning` 各自独立，互不调用。
7. `code-spec` 接管代码规范；`ata-docs` 删除 `spec.md`。
8. 仓库布局和已有安装先做 spike，再决定是否统一到 `skills/`。
9. 阶段步骤只存在于 workflow；`ata` 只做路由，避免 master 凭记忆跳过加载。

## 14. 开放问题

- spike 后确认：根 `ata` + 兄弟目录，还是统一 `skills/`。
- `assets/codex-hooks.json` 随 `ata` 安装，还是继续放仓库根供手动复制。
- 10 个 skill 的 description 最终措辞，尤其是 `ata-planning` 与 `to-plan`、`docs-review` 与 `ata-docs` 的区分。
- `code-spec` 的 references 结构：单文件规范指南，还是按“风格 / 架构 / 测试 / 审查”拆分。
- `docs-review` 的报告模板和通用审查清单。
- 是否需要 `scripts/check-suite.mjs`，以及它是否只面向维护者。

