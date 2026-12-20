# Nango Next：需求定义、运行时内核调研与重构方案

> **状态**：调研与方案草案 v1（2026-12-20），待需求确认后进入 P0 技术验证（spike）
> **关联文档**：[`desktop-refactoring-plan.md`](./desktop-refactoring-plan.md)（前一版调研）· [`orchestrator.md`](./orchestrator.md) · [`async-task-board-proposal.md`](./async-task-board-proposal.md) · [`desktop-architecture.md`](./desktop-architecture.md)

> [!WARNING]
> 第 3 节里外部项目的事实来自网络检索，**本文作者没有读过这些项目的源码**。星数、成熟度、具体 API 都可能不准，有的条目明显偏乐观（例如 DeepSeek Harness 的星数）。选型结论**必须**以 P0 的统一验收场景（§6.1）实测为准，不能依赖本文的打分。

---

## 1. 需求定义（先对齐，再谈方案）

### 1.1 背景与动机

- 现在的 Nango 面向中小团队共享，支持 Docker 部署和桌面端。实际使用中发现服务端部署在功能上限制多、复杂度高，而**个人使用的需求更强**。
- **重构的最大动力是对现有内核的担心**：当前的 runtime / harness 撑不起下文要求的编排和长周期能力。上层功能（agent 构建、测试、数据分析、成果展示等）已经比较成熟，可以较容易地改造、移植或重构。
- 因此本次重构的**重中之重是运行时内核**。首选是找到一个优秀的开源内核来“换芯”；找不到时才自研。

### 1.2 产品定位

| 项 | 定义 |
|---|---|
| 形态 | **个人桌面 AI 工作台**，单用户，本地优先 |
| 平台 | **至少 macOS 和 Windows** 桌面应用；**不再支持 Docker 和服务端部署** |
| 目标用户 | 软件工程师、AI agent 项目开发者、数据分析工程师、测试人员 |
| 仓库 | **新建仓库**（换芯或自研内核都在新仓库进行），旧仓库只作为参照 |
| 语言 | TypeScript / JavaScript / Rust / Bun；**不用 Python 做主体** |
| 兼容性 | **完全不考虑**：旧数据、旧凭证、旧配置全部丢弃，不写迁移，不留兼容代码 |

### 1.3 功能需求

**A. 运行时内核（核心，本文重点）**

| ID | 需求 | 说明 |
|---|---|---|
| R1 | 同步执行 | 对话中实时执行，流式输出 |
| R2 | 异步执行 | 后台运行，不阻塞对话；关闭窗口不影响执行 |
| R3 | 长周期任务 | 可运行数十分钟到数小时；能挂起（等审批、等补充信息、等外部事件）；**应用重启后可以恢复** |
| R4 | 多种编排模式 | **ReAct、Plan-Execute、Router、Multi-Agent（Supervisor）、Handoff**，并可扩展（例如群聊 / 辩论） |
| R5 | 并行 | 多个 agent / 子任务并行执行，然后汇聚（fan-out / join） |
| R6 | Supervisor 增强 | 管理和编排多个 agent（内置和外部），子任务完成后能**自动被唤醒**接力，可查询和管理任务 |
| R7 | AI 持续在线 | 常驻后台；由事件驱动唤醒；需要 **Event Inbox 和 Outbox** |
| R8 | 任务看板 | 实时状态、进度、待处理事项（审批 / 输入）、产物、统计；可取消和重试 |
| R9 | 产物组织管理 | 产物按项目和任务归档，可浏览、可保存、可导出 |
| R10 | Workflow | 确定性的 DAG 工作流（sql / code / chart），可由 AI 辅助生成，执行时不依赖 LLM |
| R11 | 人工介入（HITL） | 审批、提问、表单、计划确认都持久化，重启后仍可处理 |

**B. 外部 Agent 接入（统一对待）**

- 外部 agent 平台和编码 agent **一视同仁**：Nango 只作为它们的 UI 和编排方，**不单独为编码 agent 设计子系统**。
- 接入协议：**REST API、A2A、ACP、AG-UI、CLI**，全部实现统一的执行器接口。
- 编码 agent **不是重点**，日常开发直接用它们自己的应用或 CLI，以后按需接入。

**C. 本地能力**

- Skills、KB 等资产**改为文件管理**（本地目录，可以用 IDE 编辑，可以用 Git 管理）。
- 能执行本地 CLI、访问本地文件（保留路径隔离等安全边界）。
- 保留 MCP、SSH、DataSource（DuckDB）、Sandbox。

**D. 上层功能（移植或重构）**

Agent 构建、Agent 验证（Evaluation）、MCP 验证（Verification）、E2E 自动化测试（Web Auto）、数据分析、成果（Outcomes / Artifacts / A2UI / Bento / Dashboard）。

**E. 通知**

- 第一期：**桌面通知**。
- 后续：IM（Slack、Teams 等）、邮件。

**F. 去掉的部分**

RBAC、多用户登录（better-auth）、owner / visibility 字段、Docker 部署、PostgreSQL、旧数据和兼容层。

### 1.4 非目标

- 多副本、分布式、云端部署。
- 自研编码 agent，或为编码 agent 单独设计子系统。
- 团队在线协作（分享改为通过文件导出或 Git）。

### 1.5 本文的假设（请确认）

| # | 假设 | 若不成立的影响 |
|---|---|---|
| H1 | 单用户、单机；内核是**一个长驻进程**（关窗后托盘常驻） | 如果需要多设备同步，要另行设计 |
| H2 | 桌面壳继续用 Electron 可以接受（Tauri 只在内核选 Rust 时考虑） | 影响 §5 的技术栈 |
| H3 | 内置 agent 的模型凭证存放在 OS Keychain，不需要多套凭证体系 | — |
| H4 | 移动端远程审批不在第一期，但架构不能堵死（内核采用 daemon + 客户端结构） | — |
| H5 | 可以接受 P0 用约 2 周做内核选型的技术验证，然后再写业务代码 | 跳过验证，选型风险会显著上升 |

---

## 2. 现有内核为什么撑不住

| 需求 | 现状 | 根因 |
|---|---|---|
| R3 长周期 / 恢复 | 重启时，运行中的 run 一律置为失败；异步执行只靠内存订阅 | 没有 step 级检查点，也没有任务状态机 |
| R11 HITL | 审批只存在内存里，最长等 300 秒，并占用资源；后台任务一碰到需审批的工具就直接失败 | 循环被 CopilotKit `BuiltInAgent` 包住，审批没法变成持久化挂起 |
| R6 唤醒 | `delegate_async` 只会“发出去然后通知用户”，Supervisor 不会被唤醒 | 没有 inbox 和唤醒机制 |
| R4 Handoff | 前端工具触发 Provider 重新挂载，属于 UI 层的切换 | 运行时里没有“会话的当前 agent”这个概念 |
| R4 Plan-Execute / Router | 只在提示词里通过 mode directive 约束 | 没有编排原语 |
| 可控性 | 拿不到 `stopWhen` / `prepareStep`，usage 丢失，`maxTokens` 被静默忽略；CopilotKit 2.0 会打断 AI SDK 模型 | 依赖黑盒框架，升级节奏由上游决定 |

详细证据见 `async-task-board-proposal.md` §2（P-01 到 P-28）和 `orchestrator.md` §11。**结论**：这些问题不是补丁能解决的，内核需要换掉。

---

## 3. 开源内核调研

### 3.1 评估标准（由需求推导）

| 标准 | 对应需求 | 权重 |
|---|---|---|
| C1 持久化长任务：step 检查点、重启后恢复 | R2、R3 | 高 |
| C2 持久化 HITL | R11 | 高 |
| C3 编排模式覆盖（ReAct / Plan-Exec / Router / Supervisor / Handoff）与并行 | R4、R5、R6 | 高 |
| C4 持续在线：常驻、Inbox / Outbox、唤醒、cron / heartbeat、通知通道 | R7、E | 高 |
| C5 可嵌入桌面：Node / Electron 内运行，SQLite 存储 | 1.2 | 高 |
| C6 可控与稳定：核心代码可读、API 稳定、不被上游节奏绑架 | — | 高 |
| C7 语言与许可证：TS / Rust，宽松许可证 | 1.2 | 门槛 |
| C8 生态：MCP、多模型 provider、外部 agent 协议 | B、C | 中 |
| C9 承载 Nango 上层领域（数据、测试、成果）的难度 | D | 中 |

### 3.2 候选清单

**(1) 完整 Harness / 应用型（可作为“整体换芯”的底座）**

| 项目 | 语言 / 许可 | 简介 | 与需求的契合点 | 主要风险 |
|---|---|---|---|---|
| **OpenClaw** | TS（Node daemon）/ MIT | 个人常驻 AI 助理：Gateway 单进程 + 类型化 WS API；多 agent 隔离与路由绑定；`sessions_spawn` 子 agent；SQLite 会话；cron 与 heartbeat；Slack / Teams / Telegram 等 channel 插件；**内嵌 pi 作为 agent 运行时** | **C4 最强**（常驻、通道、cron），C5 好，C8 好 | 产品是以消息为中心的个人助理，没有任务看板和工作项这类持久任务模型；Plan-Exec / Router 不是原生能力；代码量大、迭代快；攻击面大（多通道接入） |
| **DeepSeek Harness (dsh)** | TS（Cordis 插件微内核）/ MIT | “一切皆插件”：模型、工具、会话持久化（JSONL / SQLite）、循环本身都可以替换；子 agent 分一次性和可续两种；带 CLI 和 Web / Desktop UI | C3 部分（子 agent）、C5、C9（插件化适合承载领域模块） | **公开预览阶段，官方明确警告会频繁出现破坏性变更**；持续在线和 Inbox 能力未知；需要学习 Cordis 范式 |
| **OpenCode** | TS + Bun / MIT | Coding agent，server/client 分离，会话、压缩、权限、ACP | C2、C6 较好 | 以编码为中心；Bun 与 DuckDB / Playwright 原生依赖的兼容性存疑；UI 是 SolidJS |
| **Goose** | Rust + Electron / Apache-2.0 | 通用 agent，MCP 一等公民，recipes、子 agent、调度 | C8 强 | 内核在 Rust，Nango 的 TS 领域需要跨语言调用；持续在线和 Inbox 弱 |
| **Holon** | Rust daemon + Web GUI / TUI | 常驻 agent 运行时：WorkItem、`WaitFor` 等待与唤醒、独立的 `inbox.db`、唤醒提示（wake hint）、worktree | **C1 和 C4 的设计最贴合需求** | 成熟度和许可证需要核实；跨语言；多 agent 编排模式未知 |
| **AgentHub + AgentBuddy** | Go + Rust 服务端，Tauri 客户端 | 长驻 agent 控制面：Teams + Channels + 看板、ACP 时间线、远程节点 | 产品形态参考价值高（看板、团队） | 偏服务端和多节点；Go/Rust 混合；嵌入桌面成本高 |
| Hermes Agent | Python / MIT | 常驻个人 agent，记忆、技能自我进化、gateway、cron | 概念参考 | **Python，排除** |

**(2) 库 / 框架型（可作为内核的某一层）**

| 项目 | 语言 / 许可 | 能提供什么 | 缺什么 |
|---|---|---|---|
| **pi-mono**（`pi-ai` + `pi-agent-core`） | TS / MIT | 极简、稳定的 agent 循环：多 provider（覆盖四种主流协议、300+ 模型）、steering 与 follow-up 队列、`transformContext` / `prepareRequest` 钩子、分支会话、压缩。**已被 OpenClaw 用作内核，实战验证充分** | **刻意不做**子 agent、计划模式和权限提示，需要自己在上层实现 |
| **LangGraph.js** | TS / MIT | 图式编排；SQLite checkpointer 按 super-step 落盘；`interrupt()` 加 `Command({resume})` 实现持久 HITL；supervisor、swarm 的预置实现覆盖 Supervisor / Handoff / Router / Plan-Exec | LangChain 消息与模型抽象较重，和其他 provider 层重复；图要静态编译；**没有 Inbox、常驻、唤醒**；依赖变化频繁 |
| **Mastra** | TS / Apache-2.0（`ee/` 商业） | supervisor agent、workflow `suspend/resume`、LibSQL 存储、Memory | 框架耦合，偏服务端；没有常驻和 Inbox |
| **VoltAgent** | TS / MIT | supervisor + 子 agent、workflow suspend/resume、LibSQL memory、可观测性 | 同上；生态较小 |
| Vercel AI SDK 6/7 | TS / Apache-2.0 | provider 层、`streamText` 步骤控制、`needsApproval`；7.x 的 WorkflowAgent | 只是循环原语；Workflow 依赖 Vercel 的 World 抽象 |
| DBOS / Absurd（SQLite 版） | TS | 通用持久执行（step 缓存、重放） | 通用引擎，不懂 agent 语义；需要评估与 agent 循环叠加后的复杂度 |

**(3) 工作台产品（只参考 UX）**

| 项目 | 借鉴点 |
|---|---|
| **Orca** | 每个任务对应 worktree + agent 终端 + diff 审阅；驱动本机已登录的 CLI agent；移动端配对后远程审批 |
| **T3Code** | 环境服务器独占机器状态，多个客户端（Web / Electron / 移动端）通过 RPC/WS 连接；provider 适配器（Codex 等） |
| **Alma** | 把多个 CLI agent 的输出收进统一聊天流；本地优先；记忆优先 |
| **AgentHub** | Teams、Channels、看板；ACP 结构化时间线 |

### 3.3 初步打分（● 强、◐ 部分、○ 弱或无、? 未知，待 spike 验证）

| 候选 | C1 长任务 | C2 HITL | C3 编排 | C4 在线 | C5 嵌入 | C6 可控 | C8 生态 | C9 承载领域 |
|---|---|---|---|---|---|---|---|---|
| OpenClaw（整体底座） | ◐ | ? | ◐ | ● | ● | ◐ | ● | ◐ |
| DeepSeek Harness（整体底座） | ? | ? | ◐ | ? | ● | ○（预览） | ◐ | ● |
| OpenCode | ◐ | ● | ○ | ○ | ◐ | ◐ | ● | ○ |
| Goose / Holon（Rust） | ◐ / ● | ◐ / ? | ◐ / ? | ○ / ● | ◐ | ◐ | ● / ? | ○ |
| LangGraph.js（编排层） | ● | ● | ● | ○ | ● | ◐ | ◐ | ◐ |
| Mastra / VoltAgent（框架） | ◐ | ● | ◐ | ○ | ◐ | ◐ | ● | ◐ |
| **pi-agent-core + 自研内核** | ●（自研） | ●（自研） | ●（自研原语） | ●（自研） | ● | **●** | ● | ● |

### 3.4 调研结论

1. **没有任何一个开源项目能同时满足 C1 到 C4**。最接近的两个：OpenClaw 强在 C4（常驻和通道），但缺任务模型和编排；LangGraph.js 强在 C1 到 C3，但完全没有 C4。
2. **整体换芯的代价**：选 OpenClaw 或 dsh 当底座，仍然要在它上面自己补持久任务、看板、Plan-Exec / Router、Outbox，并且长期追一个快速变化的上游（dsh 官方已声明会频繁破坏兼容）。我们最想要的那部分，恰恰是要自己补的部分。
3. **真正成熟、可以直接复用的是“循环层”**：pi-agent-core 极简、稳定、MIT，并且已被 OpenClaw 在常驻场景里验证过。
4. **“持续在线 + 任务内核”这层，业界的做法都是自研**（Holon、OpenClaw、Hermes、AgentHub 各有一套），而且它与产品形态强相关。这一层代码量不大（估计 3～5k 行），但它就是 Nango 的灵魂。

---

## 4. 推荐方案

### 4.1 选型结论

> **推荐路线：pi-agent-core（循环层，换芯）+ 自研持久任务与事件内核（Holon / OpenClaw 式设计）+ 移植 Nango 上层领域。**

| 层 | 选择 | 备选（P0 对比验证） |
|---|---|---|
| LLM provider + agent 循环 | **`pi-ai` + `pi-agent-core`** | Vercel AI SDK + 自写约 500 行循环 |
| 编排、持久任务、HITL | **自研内核**（§4.3、§4.4） | LangGraph.js（若 spike 证明它的 checkpointer 和 interrupt 能与 inbox 自然结合） |
| 持续在线（Inbox / Outbox / 触发器 / 通知） | **自研**；IM 通道代码后期可参考或借用 OpenClaw 的 channel 插件（MIT） | — |
| 整体换芯 | 不推荐 | **OpenClaw Gateway 作为底座**、**DeepSeek Harness 作为底座**，这两条进 P0 用同一验收场景实测，作为对照组 |

**为什么不直接整体换芯**：内核是重中之重，所以内核必须**完全可控**。上游的循环层可以替换，但任务、事件和编排这层一旦交给外部，我们会在最核心的地方被绑架，这正是今天被 CopilotKit 绑住的教训。如果 P0 实测证明某个整体底座能以很小的补丁通过验收场景，再改选它也来得及。

### 4.2 总体架构

```mermaid
flowchart TD
    subgraph Shell["Electron 桌面壳"]
        Tray["托盘常驻 / 系统通知 / Keychain / 原生对话框"]
        UI["React 19 + Vite: 聊天 / 任务看板 / Inbox / 成果 / 测试 / 资产编辑"]
    end
    subgraph Daemon["Nango Runtime (Node 24 长驻进程)"]
        GW["Gateway: Hono HTTP + WebSocket (RPC + 事件订阅)"]
        subgraph Kernel["自研内核"]
            Inbox["Event Inbox + Triggers (cron / heartbeat / file watch / webhook)"]
            Sched["调度器: session lane + 全局并发槽"]
            Task["Task / Run / Interaction 状态机 + step 检查点"]
            Orch["编排原语与策略"]
            Outbox["Outbox 投递器: 桌面通知 / IM / 邮件 / webhook"]
        end
        subgraph Exec["执行器 (统一接口)"]
            Builtin["内置 Agent (pi-agent-core)"]
            Ext["外部 Agent: REST / A2A / ACP / AG-UI / CLI"]
            Flow["确定性 Workflow DAG"]
        end
        Sec["Capability Security: 策略 / 审批 / 密钥隔离"]
        Domain["领域能力: MCP Hub / Skills / KB / DataSource+DuckDB / Sandbox / SSH / 本地文件和 Shell / 测试三件套 / Artifacts"]
    end
    Store[("SQLite 运行态 + 工作区文件 + DuckDB/Parquet")]
    UI <--> GW
    Tray <--> Outbox
    GW <--> Task
    Inbox --> Sched --> Task --> Orch --> Exec
    Exec --> Sec --> Domain
    Task --> Outbox
    Kernel --> Store
    Domain --> Store
```

关键设计约束：

- **Runtime 是 daemon，UI 是客户端**。关掉窗口，任务照常运行；以后可以加移动端或远程审批（参考 T3Code / Orca）。
- **一切工作都走同一条路径：inbox → task → run**。同步对话、异步委派、定时任务、外部事件，区别只在于“谁在等结果”。
- **执行器统一**：内置 agent、外部 agent（五种协议）、Workflow DAG 都只是 task 的执行者。编码 agent 也不例外。

### 4.3 内核数据模型（SQLite）

```mermaid
erDiagram
    session ||--o{ task : hosts
    task ||--o{ task : children
    task ||--o{ run : attempts
    run ||--o{ run_event : emits
    run ||--o{ interaction : suspends
    inbox }o--|| session : delivers_to
    subscription }o--|| session : wakes
    task ||--o{ outbox : produces
    task ||--o{ artifact : delivers
```

| 表 | 职责 |
|---|---|
| `session` | 一个对话上下文：Supervisor 主会话、子任务会话、外部 agent 会话。字段包括 `active_agent`（用于 Handoff）、`state`（idle / busy / sleeping）、压缩摘要、steering 与 follow-up 队列游标 |
| `task` | 工作单元（相当于 Holon 的 WorkItem）：目标、`strategy`（react / plan_execute / router / supervisor / workflow / external）、`plan_json`、`parent_task_id`、`join_group` 及规则（all / any / n）、交付策略（notify / continue / join）、状态、产物引用、项目 |
| `run` | 一次执行尝试：执行器类型、step 游标、token 和耗时、错误 |
| `run_event` | 追加写入的规范化事件，**每个 step 结束后提交一次**，用于回放、恢复和审计 |
| `interaction` | 持久化挂起点：审批、提问、表单、计划确认，以及过期策略 |
| `inbox` | 入站事件：用户消息、子任务终态、cron / heartbeat、文件变化、webhook、MCP 通知、外部 agent 回调。支持去重键和合并 |
| `subscription` | 唤醒规则：session 订阅的事件类型、过滤条件，选择立即唤醒、排队到 follow-up，还是合并成摘要 |
| `outbox` | 出站副作用：通知、IM、邮件、webhook。采用事务性 outbox，投递器负责重试和状态记录 |
| `artifact` | 产物索引。文件本体放在工作区 `projects/<p>/artifacts/<task>/` 下 |

另有 `schedule`、`agent_index`、`mcp_server`、`data_source` 等辅助表，都是从文件派生的索引或运行态。

### 4.4 执行语义

| 机制 | 设计 |
|---|---|
| **step 检查点** | 每个 LLM step 结束时，在同一个事务里提交 messages、工具结果和 `run.step_cursor`。崩溃后从最后完成的 step 继续；没有结果的工具调用统一回填“结果未知（执行被中断），请核实后再决定是否重试” |
| **持久化 HITL** | 需审批的工具调用 → 写入 `interaction` → run 进入 `waiting` 并释放内存和连接 → 用户处理后新建 run，带着决定继续 |
| **调度** | 同一 session 内串行（lane），全局并发有上限，可按 provider 限流；超出时排队。**优雅停机**：在 step 边界停下，下次启动时续跑 |
| **Steering / Follow-up** | 运行中收到的消息进 steering 队列，在 step 边界注入（pi-agent-core 原生支持）；run 结束后再处理的进 follow-up 队列 |
| **唤醒** | 事件写入 inbox → 按 subscription 判断：session 空闲则唤醒，新 run 注入合成的 `read_inbox` 工具调用和结果（作为数据，而不是指令）；忙碌则进 follow-up；夜间或勿扰时段则合并成摘要 |
| **零常驻提示词税** | 平时 prompt 里不携带 inbox 规则，只在被唤醒时注入未读计数和读取工具 |
| **`wait_for`** | agent 可以主动声明“等待某事件或超时”，然后进入 sleeping，由事件或超时唤醒 |
| **重试** | 内核不自动重放有副作用的工具。task 级重试由用户或 Supervisor 决定 |

### 4.5 编排：原语 + 策略

**内核只提供 7 个原语**：`spawn`、`join(all|any|n)`、`send`、`handoff`、`wait_for`、`update_plan`、`ask`。

| 模式 | 组合方式 |
|---|---|
| ReAct | 单个 run 的循环（默认） |
| Plan-Execute | planner → `update_plan` →（可选）`ask` 确认计划 → 按依赖 `spawn` 子任务 → `join` → 失败时有限次 re-plan。看板上展示计划进度 |
| Router | 规则或便宜的模型做一次分类 → `handoff` 或 `spawn`。可作为 Supervisor 的第一跳 |
| Multi-Agent / Supervisor | `spawn`（同步：在当前 run 内等待；异步：交付策略为 continue / join）+ inbox 唤醒接力 |
| Handoff | `handoff` 修改 `session.active_agent` 并写入交接摘要，属于**运行时移交** |
| 并行 | 多个 `spawn` 加一个 `join_group`，全部完成后只唤醒一次 |
| 群聊 / 辩论（后期） | coordinator 循环：选发言者 → `send` → 汇总 |
| Workflow | DAG 引擎作为执行器，可被 `spawn`，也可以独立刷新 |

Agent 定义（`agents/*.md`，frontmatter + 提示词）和 Team 定义（`teams/*.yaml`，成员、策略、并发数、权限范围）都是文件。

### 4.6 外部 Agent 执行器

```ts
interface Executor {
  kind: "builtin" | "rest" | "a2a" | "acp" | "agui" | "cli" | "workflow";
  start(ctx: RunContext): AsyncIterable<NangoEvent>;   // 规范化事件，保留 raw
  respond?(interactionId: string, payload: unknown): Promise<void>;
  cancel(runId: string): Promise<void>;
  resume?(run: RunRecord): Promise<"resumed" | "unsupported">; // 外部平台内部的断点续跑尽力而为
}
```

- 外部执行器的 run 在内核里同样有 task、事件和 interaction，看板和通知不需要区分来源。
- 实现顺序建议：AG-UI（现有 agno / Mastra / Dify 桥接可移植）→ REST → CLI → ACP → A2A。

### 4.7 文件优先的工作区

```text
~/NangoWorkspace/
├── agents/  teams/  skills/<name>/SKILL.md  kb/  workflows/  tests/
├── projects/<project>/artifacts/<date>-<task-slug>/   # 产物按项目和任务归档
├── memory/USER.md  memory/MEMORY.md                   # 跨会话记忆（借鉴 OpenClaw / Hermes）
└── exports/
<AppData>/nango/  nango.db (SQLite WAL)  cache/datasource/  runtime/pyodide/  logs/
```

文件是事实来源，SQLite 只做索引和运行态，由 watcher 负责增量重新索引。

---

## 5. 技术栈

| 层 | 选型 | 理由 |
|---|---|---|
| 桌面壳 | **Electron** | 现有托盘、自动更新、Keychain 可复用。内核在 Node 里，Tauri 收益有限（只有选 Rust 内核时才考虑） |
| Runtime | **Node 24**（Electron 启动的 sidecar 子进程） | DuckDB node-api、Playwright、node-ssh、Pyodide `--permission`、stdio MCP 都已验证。Bun 只用于脚本和工具 |
| API | **Hono + WebSocket** | 双向通道，支持 steering、审批和多客户端 |
| UI | **React 19 + Vite + TanStack Router + Zustand** | 现有约 4.5 万行组件可以迁移。**不再使用 CopilotKit** |
| 存储 | **SQLite**（`drizzle-orm/node-sqlite`，WAL）+ DuckDB / Parquet + 工作区文件 | 替代 PG18 |
| 循环 | **pi-ai + pi-agent-core** | 见 §4.1 |
| 协议 | MCP（`@modelcontextprotocol/sdk`）；外部 agent：AG-UI / REST / CLI / ACP / A2A | — |
| 删除 | Next.js、PostgreSQL、better-auth、RBAC、CopilotKit、Docker | — |

---

## 6. 实施路线

### 6.1 P0：内核选型验证（约 2 周）

**统一验收场景**（每个候选都实现同一个场景）：

> 用户让 Supervisor 完成“分析 A、B、C 三个数据集并出报告”。
> 1. Supervisor 用 Plan-Execute 生成计划，用户确认计划。
> 2. **并行** spawn 三个子 agent，其中一个调用需审批的工具。
> 3. **在执行中途杀掉进程**，然后重启。
> 4. 在 UI 中批准挂起的审批。
> 5. 三个子任务完成后，`join` **只唤醒 Supervisor 一次**，由它汇总出报告。
> 6. 发出**桌面通知**；用户中途发的补充消息以 steering 方式生效。
> 7. 另外再做一次 Router → Handoff 的会话切换。

| 候选 | 工作量 | 评估重点 |
|---|---|---|
| A. pi-agent-core + 自研内核原型 | 5～6 天 | 原型代码量、恢复的正确性、实现的清晰度 |
| B. LangGraph.js 编排层 + 自研 inbox | 3 天 | checkpointer 与 inbox 唤醒能否自然结合；抽象成本 |
| C. OpenClaw Gateway 作为底座 | 2～3 天 | 补齐任务、看板和 Plan-Exec 要改多少核心代码；能否作为库嵌入 |
| D. DeepSeek Harness 作为底座 | 2～3 天 | 插件内核能否承载持久任务；预览版 API 的稳定性 |

**产出**：ADR（选型决策记录）、Canonical Event 定义、内核表结构、工作区目录规范，以及新仓库的 AGENTS.md（继承原有的硬安全边界：路径隔离、SSRF、SQL/SSH 策略、密钥隔离）。

### 6.2 后续阶段

| 阶段 | 时长 | 交付 | 验收 |
|---|---|---|---|
| P1 内核与骨架 | 4～5 周 | 新 monorepo（`apps/desktop`、`packages/runtime`、`packages/ui`）；完整内核；内置 agent 执行器；Keychain；MCP Hub；本地文件和 Shell；文件化 Skills；UI：聊天、看板、Inbox；桌面通知 | P0 验收场景在正式代码中通过 |
| P2 编排与外部 Agent | 3～4 周 | 六种编排策略；Supervisor 常驻、heartbeat、cron；外部执行器 AG-UI / REST / CLI | Supervisor 混合编排内置和外部 agent |
| P3 领域移植 | 5～6 周 | DataSource / DuckDB / Sandbox / SSH；KB 文件化；Artifacts 与 Outcomes；Workflow DAG；Verification / Evaluation / Web Auto（用例文件化） | 旧版主要功能在新版可用 |
| P4 在线增强 | 按需 | ACP / A2A 执行器；文件 watcher、webhook、Git / CI 触发；Outbox 的 Slack / Teams / 邮件通道；移动端远程审批（可选） | 外部事件触发任务，结果推送到 IM |

---

## 7. 对 `desktop-refactoring-plan.md` 的评价（按本次澄清后的需求）

| 维度 | 评价 |
|---|---|
| ✅ 认同 | 单人本地优先的定位；文件 / SQLite / DuckDB / Keychain 的存储分层；去掉 Next.js、PG 和 CopilotKit `BuiltInAgent`；自控循环；Agent 编排与确定性 DAG 分开；Local Capability Security；统一 `IAgentAdapter`（与本文的 Executor 一致，并且已经覆盖了你要求的多协议） |
| ❌ 核心缺口：持续在线 | 没有 Inbox / Outbox、触发器、唤醒、`wait_for`、heartbeat，也没有 Supervisor 作为常驻 actor 的模型。这正是 R6 和 R7 |
| ❌ 编排模式不全 | 只有 ReAct、Plan-Exec 和 Team 拓扑，没有 Router 和运行时 Handoff（R4） |
| ⚠️ 内核选型调研不足 | 对比主要围绕编码 agent（OpenCode / Pi / Goose），没有从“内核”角度评估 OpenClaw、LangGraph.js、Holon、DeepSeek Harness 等，也没有统一的验收场景 |
| ⚠️ 路线与新决策冲突 | 文档采用原地渐进重构、坚持“每阶段可运行”、内核放在 Phase 3；现在已决定新建仓库、内核优先 |
| ⚠️ 重心偏移 | ACP 编码 agent 被列为重点（Phase 2 的标杆用例）；按新需求，编码 agent 只是普通的外部执行器 |
| ⚠️ 范围 | MCP OAuth 的 CIMD / DCR、mTLS、Exec Auth 偏企业场景，建议在 P4 按需实现；基础 OAuth PKCE 保留 |
| ⚠️ “4 张表”过于克制 | 持续在线至少还需要 `session`、`inbox`、`outbox`、`subscription` |

**总体**：这份文档的方向和存储分层可以继承，**内核部分应以本文为准**。

---

## 8. 待确认事项

1. §1 的需求定义和 §1.5 的假设 H1～H5 是否准确？
2. 是否同意 P0 用统一验收场景并行验证 A、B、C、D 四个候选，再做最终选型？
3. 内置 agent 的模型 provider：是否接受 `pi-ai` 的 provider 层替代 AI SDK？（会影响现有 provider 配置的移植方式）
4. 第一期是否需要“项目”这一层组织（工作区下多个 project），还是先用单一工作区？
