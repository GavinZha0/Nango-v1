# Nango 桌面端重构与演进方案

> **状态**：草案 v1.0（综合多轮架构探讨与代码库现状核查定稿，待最终确认后启动实施）  
> **目标定位**：`Local-First AI Engineering Workbench`（单人本地优先的 AI 工程开发工作台）  
> **参考与关联文档**：[`architecture.md`](./architecture.md) · [`desktop-architecture.md`](./desktop-architecture.md) · [`workflow-improvement.md`](./workflow-improvement.md) · [`async-task-board-proposal.md`](./async-task-board-proposal.md) · [`a2ui.md`](./a2ui.md) · [`guardrails.md`](./guardrails.md)

---

## 1. 产品定位与功能需求全景

### 1.1 定位收敛与战略转向

Nango 从早期“兼顾 Docker 多租户团队共享与桌面端的数据分析聊天工具”，正式收敛为 **单人本地优先的 AI 工程开发工作台（Local-First AI Engineering Workbench）**。

核心边界调整如下：

- **面向人群与场景**：面向软件工程师与 AI 项目开发者，覆盖 AI 应用（特别是 Data Agent：**Chatbot + Agents + MCP + Data Sources + Sandbox**）从探索、连接、编排、验证、评测到成果交付的完整开发生命周期。
- **部署形态**：聚焦**单人桌面端**，充分释放本机文件系统、Git、本地运行时、CLI 工具链与网络环境（内网 SSO、企业代理）能力；不再为在线多用户登录、组织成员管理和多租户服务端共享背负架构复杂度。
- **协作方式**：将“在线团队共享”改为**“离线导出与文件分享”**（如单文件 HTML / Bento Slides / Dashboard 导出，或通过 Git 分享本地文件化的 Skills、Workflow DAG、Agent/Team 配置与测试套件）。
- **核心设计原则**：**Nango 负责管理 Agent 的生命周期、协议连接、统一权限与工程环境；各类 Agent（内置或外接）负责完成具体任务。** Nango 不自研重型 Coding Agent，也不被任何单一 Agent Harness 绑架。

### 1.2 六大核心功能域需求清单

#### 域 1：Agent 工作空间与多范式编排（Agent Workspace & Orchestration）
- **内置自定义 Agent**：可视化与文件化配置模型凭证、提示词、MCP 工具、Skills、知识库、数据源、SSH 主机与沙箱开关。
- **Supervisor 编排增强**：
  - 支持**同步委派**与**异步后台委派**（不阻塞当前对话）；
  - 支持**并行扇出与结果汇聚（Fan-out / Join）**，任务完成后自动通知并按策略唤醒 Supervisor 接力；
  - 支持构建**Agent 团队（Agent Teams）**，可跨协议混编内置 Agent、远端 A2A Agent 与外接 ACP Coding Agent。
- **多种执行推理模式**：
  - **ReAct 模式**：标准“思考 → 调工具 → 观察”多步循环，支持执行中途纠偏与追问（Steering / Follow-up）及长上下文自动压缩（Compaction）；
  - **Plan-and-Execute 模式**：支持 Planner 生成结构化分步计划、用户确认或修改计划、Executor 按依赖分派执行、失败触发有限次 Re-plan。
- **长周期任务执行与任务看板**：
  - 支持耗时数十分钟以上的后台长任务；
  - 支持高危工具审批或人工补充信息时的**持久化挂起**（零内存占用，关闭重启应用后仍可恢复审批并续跑）；
  - 任务看板展示实时状态、步骤进度、产物预览、Token/耗时统计，支持取消与重试。

#### 域 2：全协议接入与 MCP 工具池（Connectivity & MCP Hub）
- **外部 Agent 统一接入（四大协议）**：
  - **REST API / AG-UI**：继续接入 agno、Mastra、Dify 等后端 Agent 平台；
  - **A2A（Agent-to-Agent）**：接入企业内部或第三方远端领域 Agent；
  - **ACP（Agent Client Protocol）**：外接 OpenCode、Pi、Goose 等标准 Coding Agent，并通过兼容适配器（CLI / 官方 API 桥接）按需接入 Cursor、GitHub Copilot、Devin 等编码 Agent，为工作台补充编码能力。
- **MCP 连接与工具池（MCP Connection & Capability Manager）**：
  - 支持 `stdio`、`SSE`、`Streamable HTTP` 全传输协议，保持连接复用、健康检查、命名空间隔离与优雅降级；
  - **跨部门多样化下游鉴权**（核心诉求）：除基础 API Key / Bearer Token / Basic Auth / 自定义 Header 外，必须支持 **OAuth 2.1（PKCE + 浏览器回环回调 + Token 自动续期，覆盖 Pre-registered / CIMD / DCR）**、**mTLS 客户端证书与企业内网自定义 CA**、系统代理透传，以及兜底企业非标认证的 **受控 `Exec Auth Command` 钩子**。

#### 域 3：本地优先的工程与数据资源（Local-First Engineering Resources）
- **文件优先资产管理**：Skills（标准 `SKILL.md` + `scripts/`）、Knowledge Base（结构化目录与 Markdown 页面）、Agent/Team 定义、Workflow Spec、测试套件回归**本地文件系统**，天然支持 IDE 直接编辑与 Git 版本控制。
- **数据源直连与分析缓存**：直连 Postgres、MySQL、MariaDB、Vertica 等数据库，受控 SQL 策略校验，利用嵌入式 DuckDB 落盘只读 Parquet 缓存供分析代码复用。
- **SSH 主机访问**：面向开发者部署、巡检与远程调试需求，支持主密钥固定、正则命令策略、凭证注入与受控执行。
- **多形态代码执行沙箱（Sandbox）**：支持隔离运行 Python/Node 分析与验证代码，按需在 **Pyodide WASM（零 Docker 依赖）**、**本地受控环境** 与 **本地 Docker 容器** 之间切换，支持只读挂载 Parquet 数据缓存。
- **本地工作区与代码隔离**：受控路径范围的宿主机文件读写、本地 Shell 命令与 Git / Git Worktree 项目管理。

#### 域 4：确定性数据 DAG 工作流（Workflow & Data Engine）
- **AI 辅助生成与修改**：放弃从嘈杂聊天记录里猜测血缘的反推模式，改为提供清晰的声明式 DAG JSON Schema 与工作流编辑/校验工具，由 Agent 辅助生成、修改并试运行工作流。
- **脱离 LLM 的确定性独立执行**：保存后的工作流由执行引擎脱离大模型独立运行与定时/手动刷新，保证结果确定性、零 Token 消耗与低延迟。
- **数据与展示分离**：坚持 `sql`（数据提取）、`code`（Python 清洗/建模/聚合）、`chart`（图表数据与配置）三类强契约节点，支持参数化 `input_schema` 与筛选器绑定、节点级缓存、完整数据与 LLM 预览分离、以及显式快照保存。

#### 域 5：独立成果画布与 AI 辅助 Dashboard（Outcomes & Presentation）
- **成果独立展示与管理**：将图表、图片、HTML 网页、Bento 幻灯片（16:9 增量编辑）、Markdown 报告、交互界面从杂乱的对话流剥离到独立的 **Outcomes 面板**，并支持一键沉淀为持久化 **Artifacts**。
- **双 UI 协议支持**：
  - **A2UI**：作为 Nango 内部生成界面与 Dashboard 的统一声明式协议，**保留 ECharts 并将其包装为 A2UI Custom Component**，搭配 KPI、Table、Filter 等组件目录；
  - **MCP Apps（`io.modelcontextprotocol/ui`）**：作为外部 MCP Server 自带交互 UI（`ui://`）的宿主渲染机制，运行在受控沙箱 `<iframe>` 中并通过 JSON-RPC `postMessage` 安全回传交互与工具调用。
- **AI 辅助组合构建 Dashboard**：不做重型手工拖拽排版编辑器，采用独立 Dashboard 声明式 Schema 引用 Artifact / Workflow ID，由 AI 辅助组合布局、透传全局筛选参数并支持脱离对话独立刷新。
- **导出与分享**：支持将单图表、Bento Slides、报告与 Dashboard 导出为离线可分享静态包或配置文件。

#### 域 6：三层自动化测试与评测体系（Quality & Evaluation）
- **接口层（Verification）**：针对 MCP 工具的确定性断言测试（JSON Schema、JSONPath、沙箱 JS 表达式、跨用例变量引用）。
- **智能体层（Evaluation）**：针对 Agent 对话与任务质量的随机性评测（LLM-as-Judge + 自定义评测维度定义 + 批量回归）。
- **UI 端到端层（Web Auto）**：基于 Playwright MCP 的浏览器自动化回归，结合确定性断言与 LLM 视觉评估。
- **Test Automation Copilot**：保留并增强专用 `tester` 角色辅助生成、维护和归因分析三层测试套件。

### 1.3 安全与非功能需求：Local Capability Security

放弃多人 RBAC **绝不等于放松安全**。面对 Prompt Injection、外部跨部门 MCP Server、外部 Coding Agent、SSH 与本地脚本执行，建立四层 **本地能力授权模型（Local Capability Security）**：

| 安全层级 | 核心职责 | 典型约束示例 |
|---|---|---|
| **1. Credential（凭证层）** | OS Keychain 加密托管、OAuth 续期与撤销、全链路脱敏 | 明文密钥永不进入 LLM 上下文、日志或前端界面 |
| **2. Capability（能力层）** | 细粒度声明每个 Agent / Team 成员可访问的工具与资源范围 | Data Agent 仅可查指定库；Coding Agent 仅限当前 Git Worktree |
| **3. Policy（策略层）** | 统一执行文件路径范围、SQL 只读/表白名单、SSH 命令正则、Sandbox 断网策略、MCP Apps CSP 策略 | 所有内置与外部工具调用强制经过同一安全拦截管线 |
| **4. Approval（审批层）** | 按调用参数动态触发高危操作人工确认，支持持久化挂起与审计日志 | 写库、高危 SSH、删除文件、未知外部写操作 MCP 必须确认 |

---

## 2. 整体架构、分层与技术选型

### 2.1 分层架构总览

系统拆分为清晰解耦的五层，彻底解除业务逻辑对 Next.js 运行时的耦合：

```mermaid
flowchart TD
    subgraph L1["1. Desktop Shell & UI Layer (Electron + React 19 + Vite)"]
        UI_Chat["Chat / Agent Teams / Task Board"]
        UI_Outcomes["Outcomes & Dashboard Canvas (A2UI + ECharts + MCP Apps Host)"]
        UI_IDE["Resource Editors / Workflow Inspector / 3-Tier Test Suite UI"]
    end

    subgraph L2["2. Protocol & Event Convergence Layer"]
        AGUI["AG-UI SSE & Interrupt Transport (Client <-> Server)"]
        Canonical["Nango Canonical Agent Event Model (Normalized + Raw Payload)"]
    end

    subgraph L3["3. Local Application Runtime (Node 24 LTS + Hono)"]
        Orch["Orchestration Core (Supervisor / ReAct / Plan+Execute / Teams / Task Machine)"]
        Sec["Local Capability Security (Credential / Capability / Policy / Approval)"]
        Adapters["External Agent Adapters (ACP / A2A / AG-UI / REST / CLI-API)"]
        McpMgr["MCP Connection & Capability Manager (Pool + OAuth 2.1 + ExecAuth)"]
        Engines["Domain Engines (Declarative DAG / Outcomes & Artifacts / 3-Tier Test)"]
    end

    subgraph L4["4. Execution & External Connectivity Layer"]
        ExtAgents["External Agents (OpenCode / Pi / Goose / Cursor / Agno / Dify / A2A)"]
        ExtTools["MCP Servers (Local stdio & Cross-Dept HTTP/SSE)"]
        ExecEnv["Execution Env (Pyodide WASM / Local Python / Docker / SSH / Git Worktree)"]
        ExtDB["External Databases (Postgres / MySQL / MariaDB / Vertica)"]
    end

    subgraph L5["5. Local Persistence & Vault Layer"]
        Files["Local Workspace Files (Skills / KB / Teams / Workflows / Tests - Git Friendly)"]
        SQLite["Embedded SQLite via node:sqlite (Tasks / Runs / Events / Interactions / Index)"]
        Duck["Embedded DuckDB + Parquet Cache (Read-only Data Channel)"]
        Vault["OS Secure Keychain (Windows DPAPI / macOS Keychain)"]
    end

    UI_Chat & UI_Outcomes & UI_IDE <--> AGUI
    AGUI <--> Canonical
    Canonical <--> Orch & Engines
    Orch --> Sec
    Sec --> Adapters & McpMgr & Engines
    Adapters <--> ExtAgents
    McpMgr <--> ExtTools
    Engines --> ExecEnv & ExtDB
    Orch & Engines & McpMgr --> Files & SQLite & Duck
    Sec --> Vault
```

### 2.2 协议栈与边界约定

| 通信边界 | 采用协议 | 设计边界与分工 |
|---|---|---|
| **前后端实时流** | **AG-UI**（SSE + Interrupt） | 统一承接对话文本、工具状态、审批挂起与任务进度；通过扩展事件透传非标准负载 |
| **内部事件建模** | **Nango Canonical Event Model** | 不强行无损压扁上游协议，统一抽象文本、生命周期、工具、审批、文件 Diff、Artifact，同时保留 `raw` 负载 |
| **内部动态 UI** | **A2UI**（含 ECharts 自定义组件） | 负责 Agent 动态生成的报表、图表、表单与 AI 组合 Dashboard；通过 `dataModel` 承接 DAG 数据刷新 |
| **外部工具 UI** | **MCP Apps**（`io.modelcontextprotocol/ui`） | 负责外部 MCP Server 自带的 `ui://` HTML 交互界面，运行在受控沙箱 `<iframe>` 中，通过 `postMessage` JSON-RPC 回调宿主 |
| **外部 Agent 接入** | **ACP / A2A / AG-UI / REST** | 均实现统一 `IAgentAdapter`；原生协议优先，缺少标准接口的商业 Coding Agent 通过可选 CLI/API Adapter 桥接 |
| **工具与资源接入** | **MCP** | 所有外部工具统一经由 `MCP Connection & Capability Manager` 纳管、鉴权与策略审查 |

### 2.3 本地存储分层与现有表迁移策略

将现有 PostgreSQL 中的 40 张表按职责一分为三，实现彻底瘦身：

| 存储介质 | 承载内容 | 对应现有表迁移去向 |
|---|---|---|
| **直接删除** | 多人注册、登录会话、登录审计、租户可见性字段 | 删除 `user`、`session`、`account`、`auth_token`、`login_event` 及各表 `owner_id` / `visibility` 约束 |
| **本地文件（File-First）** | Skills、Knowledge Base、内置 Agent/Team 定义、Workflow Spec JSON、三层测试用例定义 | `skill` / `skill_file`、`kb_collection` / `kb_page`、`builtin_agent`、`workflow.spec`、各 `*_suite` / `*_case` 落盘为人类可读、Git 友好的目录文件 |
| **嵌入式 SQLite（`node:sqlite`）** | 运行时态数据、长周期任务状态机、索引与审计日志 | 新增 `task` / `run_interaction`；迁入 `entity_run`、`entity_run_event`、`thread_metadata`、`notification`、`schedule`、`artifact`（元数据与快照索引）、`dashboard`、`data_source`、`ssh_server`、`mcp_server`、`credential`（仅存非密元数据与 Keychain 引用）、`safety_policy`、`safety_interception_log`、各 `*_run` / `*_result` |
| **DuckDB + Parquet** | 外部数据源提取结果与 DAG 节点间大表数据通道 | 延续现有 `.cache/datasource/` 只读 Parquet 机制，增加不可变 generation 与自动 GC |
| **OS Keychain** | 所有 API Key、数据库密码、SSH 私钥口令、OAuth Access/Refresh Token | 统一经 Electron `safeStorage` / 系统钥匙串托管，SQLite 不落明文 |

### 2.4 核心技术选型与取舍理由

| 层次 | 推荐选型 | 放弃/延后项 | 选型依据（基于当前代码库实情） |
|---|---|---|---|
| **桌面壳** | **保留现有 Electron** | 延后 Tauri v2 | 现有 `desktop/` 已跑通托盘常驻、自动更新、Keyring、原生目录选择；避免在架构重心期陷入 Rust/Tauri 壳迁移泥潭，等前后端彻底解耦后再按需评估 |
| **前端框架** | **React 19 + Vite** | 剥离 Next.js SSR / App Router | 保留全部现有 React UI 资产（Outcomes、A2UI、ECharts、Bento、测试 UI），摆脱 Next.js standalone 打包与 `.pnpm` Junction 复杂性 |
| **本地运行时** | **Node.js 24 LTS** | 暂不切换 Bun | 桌面端已内置 Node 24；Pyodide WASM 沙箱强依赖 Node 24 `--permission` 标志；`@duckdb/node-api`、Playwright、`node-ssh` 在 Node 24 已充分验证；Node 24 原生内置 `node:sqlite`，无迁移风险 |
| **本地 API 层** | **Hono**（轻 HTTP/SSE） | 剥离 Next.js Route Handlers | 极简、TypeScript 友好、Web Standards Request/Response 原生兼容流式 SSE，方便独立测试与打包 |
| **本地数据库** | **`node:sqlite` + Drizzle ORM (`sqlite-core`)** | 移除 Portable PostgreSQL 18 | 干掉数百 MB 的独立 PG18 进程集群与启停守护，WAL 模式完全满足单人高并发读写 |
| **Agent 循环** | **Vercel AI SDK（6.x / 评估 7.x）自控 Loop** | 剥离 CopilotKit 服务端 `BuiltInAgent` 黑盒 | 拿回步骤控制（`stopWhen`/`prepareStep`/`onStepFinish`）、动态 `needsApproval` 审批中断与 Context Compaction 控制权；避免被 CopilotKit 大版本切换 TanStack AI 牵制 |
| **数据分析** | **嵌入式 DuckDB 2.0 + Parquet** | 保留不变 | 已深度验证，支持多库连接与零拷贝大表缓存 |
| **UI 图表** | **A2UI + ECharts（自定义组件）+ MCP Apps** | 不删 ECharts | A2UI 负责协议、布局与 `dataModel` 解耦，ECharts 提供专业大数据可视化能力，MCP Apps 承接外部工具 UI |

---

## 3. 前期探讨总结、方案对比与最终结论

### 3.1 探讨演进脉络

整个架构决策经历了三轮关键收敛：
1. **第一轮（多租户 Web+Docker 假设）**：确认 Nango 已沉淀 771 个 TS/TSX 源文件与 357 个测试文件，远非薄原型，短板集中在工作流与异步编排内核。
2. **第二轮（单人桌面端 + 跨部门 MCP 鉴权 + 放开语言限制）**：卸掉多租户 RBAC 与 PG18 包袱，明确本地文件优先、导出分享、MCP OAuth 2.1 与“A2UI 容器 + ECharts 自定义组件”。
3. **第三轮（明确 Coding Agent 仅靠 ACP 外接 + 全协议矩阵 + 双评审校准）**：明确 Nango 的本质是 **多协议编排中枢与工程工作台** 而非 Coding Agent Harness；踩下“大爆炸式换栈（Tauri/Bun/一次性重写）”的刹车，确立渐进解耦与 `Local Capability Security` 安全模型。

### 3.2 开源方案横向对比与定位

| 开源项目 | 技术栈 / 协议 | 核心长处 | 与 Nango 目标的差距 | 在 Nango 中的最终角色 |
|---|---|---|---|---|
| **OpenCode** | Bun + TS + SQLite + Tauri / **MIT** | 顶级 Coding Agent Loop、上下文压缩、权限确认、`@opencode/sdk` 进程内模式、支持 ACP 与 MCP OAuth | 单 Agent Coding 心智，非多协议编排中枢，无数据 DAG / A2UI / 三层测试 / Agent Teams | **首选外接 Coding Agent**（优先 ACP 接入，可选 SDK 增强） |
| **Pi-mono** | TS / **MIT** | 极简可控的 `pi-agent-core` Loop、原生 Steering/Follow-up 队列、JSONL 分支会话 | 刻意极简，无任务持久化、无工具治理、无上层工程子系统 | **轻量外接 Coding Agent + Loop 设计蓝本**（借鉴队列与分支） |
| **Goose / `oi-kit`** | Rust + Electron / **Apache 2.0** | 原生 MCP 一等公民、OAuth 2.1、MCP Apps、ACP、可序列化 Rust 状态机 | 跨语言割裂，需重写 Nango 绝大部分 TS 业务与测试生态（A2UI/Playwright/断言 VM） | **第二批外接通用 Agent（经 ACP）**，不作为重构底座 |
| **Mastra** | TS / **Apache 2.0** (`ee/` 商业) | 完整 TS 框架、Graph Workflow + Postgres `suspend/resume`、Memory | 偏服务端 Web 框架、工作流偏代码静态定义、易产生框架耦合 | **保留为可选外部 Agent 后端**，不作为主内核 |
| **DBOS / Temporal** | TS + Postgres / 独立集群 | 工业级 Durable Execution 与步骤缓存 | DBOS 强绑定 Postgres（不兼容 SQLite）；Temporal 需独立集群，违背轻量桌面端原则 | **不引入**；单机持久化由 SQLite 任务状态机自主掌控 |
| **AI SDK 7 `WorkflowAgent`** | TS / Apache 2.0 | 原生持久化步骤与 HITL 审批 | 依赖 Vercel Workflow Runtime，本地 SQLite 桌面打包适配尚需验证 | **保持跟踪，暂不强绑定**；先以清晰的自控 Loop + 独立持久化层落地 |

### 3.3 七项最终架构拍板

1. **路线选择**：**保留 Nango 产品主体与核心 TS/React 业务资产，进行 Local-First 渐进重构**，不基于任何单一 Agent Harness Fork 重写。
2. **核心定位**：Nango 是 **Agent Orchestration & Engineering Workbench**，OpenCode / Pi / Goose / Cursor 等均作为外部执行节点通过 Adapter 接入。
3. **双引擎分离**：**长周期 Agent 编排引擎**（非确定性、含 LLM、状态机）与 **声明式数据 DAG 引擎**（确定性、无 LLM、面向刷新）严格拆分为两套独立引擎。
4. **安全升维**：放弃多用户 RBAC，升级为 **Local Capability Security（四层授权）**，所有 Agent 与工具调用统一经过安全网关。
5. **底座克制**：先保留 **Electron + Node 24 LTS**，避免同时切换 Tauri 与 Bun 带来的不可控兼容风险；重点解耦 Next.js、迁 Vite、PG18 迁 `node:sqlite` 与资源文件化。
6. **协议与 UI 边界**：服务端维护 **Canonical Event Model** 承接四类外部协议；UI 统一由 **A2UI（挂 ECharts 自定义组件）+ MCP Apps（沙箱 iframe）** 承载。
7. **反过度设计**：任务持久化聚焦 **4 张核心表**，数据 DAG 坚持 **3 类强契约节点**，MCP OAuth 面向企业内网按 **Pre-registered → CIMD → DCR → 静态/mTLS → 白名单 Exec Auth** 顺序落地。

---

## 4. 重构方向、核心重点与落地实现方案

### 4.1 重构总策略：先抽离、再瘦身、渐进可运行

坚决避免开一个持续数月、测试全红的“大重构分支”。每一阶段交付后应用都必须**可启动、可打包、核心测试通过**。

### 4.2 六大核心模块实现方案

#### 重点 1：去 Next.js 化与本地目录布局（Application Runtime 解耦）
- **服务端抽离**：将 `src/lib/` 中的业务逻辑彻底剥离 `next/headers`、`next/server` 依赖，收拢为独立的 `packages/runtime`（基于 Hono + Node 24 启动本地 HTTP/SSE 服务）。
- **前端剥离**：将 `src/components/`、`src/store/`、`src/hooks/` 迁移到独立的 `packages/web`（Vite + React 19 + React Router / TanStack Router），消除 Server Components 耦合。
- **本地工作目录规范（File-First）**：
  ```text
  <WorkspaceRoot>/               # 默认 ~/nango_workspace（支持按 Project 切换与 Git 管理）
  ├── agents/                    # 内置 Agent 声明 (*.yaml / *.json)
  ├── teams/                     # Agent Team 拓扑配置 (*.yaml / *.json)
  ├── skills/                    # 标准本地技能目录 (<skill-name>/SKILL.md + scripts/)
  ├── kb/                        # 结构化知识库目录 (Markdown 文件夹树)
  ├── workflows/                 # 声明式数据 DAG JSON (*.workflow.json)
  ├── dashboards/                # AI 组合 Dashboard 声明 (*.dashboard.json)
  ├── tests/                     # verification / evaluation / web-auto 测试套件文件
  └── exports/                   # 导出的独立 HTML / Bento / Dashboard 分享包

  <AppDataDir>/                  # %APPDATA%/nango 或 ~/Library/Application Support/nango
  ├── nango.db                   # SQLite (WAL 模式：任务、运行记录、事件流、审计、索引)
  ├── cache/datasource/          # DuckDB 生成的只读 Parquet generation 缓存
  ├── runtime/pyodide/           # 本地 WASM 沙箱缓存
  └── logs/                      # 结构化脱敏日志
  ```

#### 重点 2：MCP Connection & Capability Manager 与多样化鉴权
将现有 `src/lib/mcp/` 升级为完整的本地 MCP Host：
- **统一 Auth Profile 抽象**：每个 MCP Server 独立绑定一种认证策略：
  1. **OAuth 2.1（企业优先顺序）**：优先支持手动填写 **Pre-registered Client ID / Secret**（适配企业内网 IdP）；其次支持 **CIMD**（RFC/IETF URL-based Client Metadata）；最后兼容 **DCR**（RFC 7591）。通过 Electron 拉起系统浏览器完成授权，本地临时回环端口（`127.0.0.1:<ephemeral>/oauth/callback`）接收授权码并强制 **PKCE S256**，Token 存入 OS Keychain 并由连接池在过期前静默刷新。
  2. **静态与传输安全**：Bearer Token、自定义 Header、Basic Auth、OAuth2 Client Credentials、自定义 CA 证书路径、mTLS 客户端证书与系统代理配置。
  3. **受控 `Exec Auth Command`**：仅允许用户在桌面配置界面显式配置本地可执行文件白名单、固定参数与超时，执行时剥离敏感环境变量并对输出脱敏；**严格禁止 Agent 或外部配置自行修改认证命令**。
- **MCP Apps 宿主实现**：
  - 发现阶段识别工具元数据中的 `_meta.ui.resourceUri`（`ui://`）与 `_meta.ui.csp`；
  - Outcomes 面板渲染沙箱 `<iframe>`（`sandbox="allow-scripts"`，强制注入声明的 CSP）；
  - 通过 `window.postMessage` 实现标准 JSON-RPC 双向桥接：宿主下发 `ui/initialize`（主题/尺寸）与 `tool-input`/`tool-result`；iframe 发起的 `tools/call` 必须重新进入 Nango 的 **Local Capability Security** 策略与审批管线，`ui/update-model-context` 则安全回注当前会话上下文。

#### 重点 3：多协议外部 Agent 适配与规范化事件模型
- **统一接口**：在 `src/lib/backends/` 基础上统一为 `IAgentAdapter`（涵盖 `builtin`、`acp`、`a2a`、`agui`、`rest`，以及可选的 `cli-bridge`）：
  ```ts
  interface IAgentAdapter {
    readonly protocol: "builtin" | "acp" | "a2a" | "agui" | "rest" | "cli";
    discoverCapabilities(config: AgentConfig): Promise<AgentCapabilities>;
    startRun(ctx: RunContext): AsyncIterable<NangoAgentEvent>;
    respondInteraction?(runId: string, interactionId: string, payload: unknown): Promise<void>;
    cancelRun(runId: string): Promise<void>;
  }
  ```
- **ACP Adapter 实施要点**：
  - 使用官方 `@agentclientprotocol/sdk`（默认 ACP v1 稳定入口，启动时完成能力协商），管理本地 `stdio` 子进程生命周期（如 `opencode acp`、`goose acp`）及进程树清理；
  - 将 ACP 事件映射为 `NangoAgentEvent`：流式文本/思考归入通用消息事件，权限请求归入 `interaction.requested`，文件变更与终端输出归入扩展事件 `artifact.diff` / `terminal.chunk` 并保留 `raw` 字段，避免信息丢失。
  - 对于暂未开放标准 ACP 的商业编码工具（如部分版本的 Cursor / Copilot / Devin），仅在有稳定官方 CLI 或 API 时提供薄桥接，不维护脆弱的私有逆向协议。

#### 重点 4：自控编排内核与长周期任务引擎
严格拆分为 **三层职责** + **四张 SQLite 核心表**：
- **三层架构**：
  1. **Agent Runtime**：基于 AI SDK 直接封装 `runAgentLoop()`，掌控 `stopWhen`、`prepareStep`、动态 `needsApproval`、**Steering / Follow-up 队列**（运行中途插入用户指令）与 **Context Compaction**（超过 token 阈值时自动摘要压缩历史）。
  2. **Task Orchestrator**：管理状态迁移（`queued → running → waiting_interaction → completed / failed / cancelled`）、本地并发信号量、优雅停机断点保存、崩溃恢复提示、并行扇出与 `join_all` 汇聚唤醒。
  3. **Execution Storage（4 张精简核心表）**：
     - `task`：跨重试稳定的工作主键（含 `mode: react | plan_execute | team`、`plan_json`、父子关系 `parent_task_id`、汇聚组、交付状态）；
     - `entity_run`：单次执行尝试（关联 `task_id`、统计耗时/Token/错误）；
     - `entity_run_event`：合并落盘的规范化事件时间线（支撑回放与取证）；
     - `run_interaction`：持久化的待审批/待输入挂起点（刷新或重启桌面端后依然可点击批准并由 Orchestrator 拉起新 `entity_run` 按原参数续跑）。
- **三种模式统一收口**：
  - **ReAct**：单个 `task` 直接运行 `runAgentLoop()`；
  - **Plan-and-Execute**：`task` 先执行 Planner 步骤产出结构化 `plan_json`（按需挂起 `run_interaction` 给用户确认），批准后由 Executor 依次或按 DAG 依赖创建子 `task` 执行，单步失败支持回流 Planner 做有限次 Re-plan；
  - **Agent Teams**：加载 `teams/<name>.yaml`（定义成员列表、协议来源、权限范围、拓扑模式 `supervisor | sequential | fan_out_join`、最大并发数），通过统一的 `delegate_task` / `join_tasks` 内部原语编排跨协议成员协作。

#### 重点 5：AI 辅助生成的声明式数据 DAG 引擎
沿用并精简 [docs/workflow-improvement.md](file:///d:/AI/nango/docs/workflow-improvement.md) 的核心契约，彻底砍掉“从聊天反推血缘”的复杂抽取器：
- **三类强契约节点**：仅保留 `sql`（参数化查询数据源，落盘只读 Parquet 或内联小表）、`code`（Python 沙箱分析，读取上游 Parquet/JSON 并产出结构化表）、`chart`（绑定上游数据表生成标准 ECharts option）。
- **AI 辅助 authoring 工具链**：为 Data Agent 挂载 4 个一等工具——`create_workflow`、`patch_workflow`、`validate_workflow`（静态检查依赖环、参数绑定、SQL 策略、Code 安全扫描）和 `test_run_workflow`（实际试跑并返回预览与诊断）。
- **确定性独立刷新**：保存为 Artifact 后，用户修改 Filter 参数点击 Refresh，由纯 TypeScript DAG 执行器脱离 LLM 异步运行，结果写入持久化快照并推送更新。

#### 重点 6：A2UI + ECharts 统一成果画布与 AI 组合 Dashboard
- **图表大一统**：在 Nango A2UI Catalog 中注册一等自定义组件 `EChartWidget`（接收 `optionTemplate` + `dataModel` 绑定路径），使单个图表和复合面板共享同一渲染内核与深浅主题。
- **Dashboard 独立 Schema**：`*.dashboard.json` 仅描述网格布局、全局参数定义、组件引用（`artifactId` / `workflowId` + 参数映射）与 A2UI 排版节点，与底层数据 DAG 彻底解耦。
- **AI 辅助构建与增量编辑**：复用 Bento Slides 验证成功的双工具 + 纯 Reducer 模式（`generate_dashboard` / `edit_dashboard`），支持用户用自然语言增删卡片、调整比例、绑定全局筛选器，并支持一键导出离线静态 HTML 分享包。

---

### 4.3 渐进式实施路线图（含两种推进节奏选择）

为避免陷入“长期纯重构无功能产出”，将原 Phase 1 拆分为 3 个可独立验收的微阶段（`1A / 1B / 1C`）：

| 阶段 | 核心交付物 | 验收标准 |
|---|---|---|
| **Phase 0（1 周）** | 契约冻结与兼容清单：定稿本地目录规范、4 张任务表 Schema、`NangoAgentEvent` 接口、MCP Auth Profile 类型 | 设计文档评审通过，现有主干测试基线全绿 |
| **Phase 1A（2 周）** | **单人模式减负与文件化先行**：移除登录/注册/多租户 RBAC 逻辑；升级为 Local Capability Security 四层骨架；Skills 与 KB 迁移为本地文件夹驱动 | 启动桌面端免登录直入工作区；本地编辑 `SKILL.md` 即时生效；安全护栏测试全通过 |
| **Phase 1B（2~3 周）** | **前后端解耦**：业务层抽离 Next.js 迁入独立 Node 24 + Hono Runtime；React UI 迁入 Vite，挂载到现有 Electron 壳 | 彻底移除 `.next/standalone` 与 `.pnpm` Junction 打包流程，桌面端独立启动运行 |
| **Phase 1C（2 周）** | **去 PG18 换 SQLite**：Drizzle 切 `sqlite-core`（基于 Node 24 原生 `node:sqlite` + WAL），移除 Portable PostgreSQL 18 打包与守护进程 | 安装包体积与冷启动耗时显著下降；全量单元与核心 E2E 测试在 SQLite 下通过 |
| **Phase 2（3 周）** | **MCP Hub 与 ACP 接入**：升级 MCP Manager（Pre-registered / CIMD / DCR OAuth 2.1 + Keychain + 白名单 Exec Auth + MCP Apps 宿主）；落地 `IAgentAdapter` 与 ACP Adapter（率先接通 OpenCode / Goose） | 可经浏览器 SSO 登录接入企业 OAuth MCP Server；在工作台内直接调用外接 OpenCode 完成编码并在 Outcomes 渲染 Diff 与 MCP App |
| **Phase 3（3~4 周）** | **自控编排与长周期任务**：服务端拿掉 CopilotKit `BuiltInAgent` 黑盒，用 AI SDK 自控 Loop（含 Steering + Compaction）；落地 4 表任务状态机、持久化 `needsApproval` 审批、ReAct / Plan-and-Execute / Agent Teams 与任务看板 | Supervisor 可并行委派 Data Agent + ACP Coding Agent + Tester 协同完成任务；审批挂起时重启软件后可无缝恢复续跑 |
| **Phase 4（3 周）** | **DAG v2 与 AI Dashboard**：落地 3 节点声明式 DAG 引擎与 Agent 生成/试跑工具链；A2UI 注册 `EChartWidget`；实现 AI 辅助组合 Dashboard 与离线 HTML 导出 | Data Agent 辅助生成并验证 SQL→Python→Chart DAG；脱离 LLM 修改参数独立刷新 Dashboard 并导出可分享静态页 |
| **Phase 5（按需演进）** | **工程生命周期深化**：Git Worktree 隔离、测试套件文件化与统一报告导出；按实际内存/包体积痛点再决定是否将 Electron 替换为 Tauri v2 | 单项目内打通“需求 → 编码 → 数据分析 → 三层测试 → 成果导出”闭环 |

> **排期弹性说明**：如果你更迫切想尽早用上新能力，可以在完成 **Phase 1A（免登录 + 文件化 Skills）** 后，**先执行 Phase 2 & 3（MCP OAuth + ACP + 编排内核）**，再回头完成 **Phase 1B & 1C（脱 Next.js + PG 迁 SQLite）**——因为现有 Electron 已内置可运行的 PG18，两条顺序在技术上完全兼容。

---

## 5. 业内方案参考与最简实践

### 5.1 业内标杆参考及精准借鉴点

| 标杆项目 | 最值得借鉴的工程设计 | 明确不照搬的部分 |
|---|---|---|
| **OpenCode** | Server/Client 彻底解耦的本地服务架构；颗粒度清晰的多阶段请求处理与自动 Context Compaction；SQLite + Drizzle 本地持久化模式 | 不照搬其 SolidJS 前端，不把整个工作台绑定到纯代码目录会话模型 |
| **Pi-mono (`pi-agent-core`)** | 极简透明的事件驱动 Agent Loop；一等公民的 **Steering / Follow-up 消息队列**（允许运行中无缝纠偏）；分支会话树思想 | 不照搬其完全无数据库/无安全治理的裸工具思路 |
| **Goose / Zed（ACP & MCP Apps）** | 将 **ACP** 作为标准化 Coding Agent 插槽（能力协商 + 子进程管理）；将 **MCP Apps** 作为受控沙箱 iframe 扩展机制，安全边界清晰 | 不照搬 Goose 的纯 Rust 重写路线，保留 Nango 在 TS 协议生态的高迭代效率 |
| **Claude Code / Cursor** | 本地文件系统 `SKILL.md` 规范；面向并发编码任务的 **Git Worktree 物理隔离**（防止多 Agent 改代码互相踩踏） | 不自研底层代码补全/编辑 Agent，交由外接 Coding Agent 完成 |
| **Obsidian** | **Local-First 文件优先哲学**：用户核心资产永远是本地透明可读的 Markdown/JSON 文件（Git 友好、永不锁死），数据库仅做衍生索引与运行时状态 | — |

### 5.2 面向 Nango 的 8 条“最简实践”守则

在单人或极小团队推进重构时，守住以下 8 条约束可防止项目再度膨胀失控：

1. **核心表够用就好，坚决不预建空壳抽象**：长周期编排死守 `task` / `entity_run` / `entity_run_event` / `run_interaction` 4 张表，先跑通真实多 Agent 协作再按需加字段。
2. **数据 DAG 死守 3 节点**：`sql` + `code` + `chart` 已覆盖 95% 数据分析场景；Python 节点本身就能完成清洗、关联、聚合，不为“看起来完整”去造十几种冗余节点。
3. **能用文件落盘的配置，绝不塞进数据库**：Skills、KB、Agent/Team、Workflow、Tests 全部文件优先，编辑用现成 IDE、版本管理用现成 Git、分享直接发仓库或压缩包，直接省掉大量 CRUD 与版本历史代码。
4. **能用 Node 24 原生能力，就不引入新运行时**：内置 `node:sqlite` + 原生 `--permission` 沙箱 + 现有 Electron 壳，一次规避 Bun 兼容坑和 Tauri 重写坑。
5. **协议适配遵循“标准优先 + 最小桥接”**：优先对接标准 MCP / ACP / A2A / AG-UI；没有开放标准接口的商业工具不强行做重型逆向封装。
6. **Agent Loop 宁可自己写 300 行清晰代码，不用黑盒框架**：基于 AI SDK 直接控制循环、审批中断和事件落库，任何异常都能在一分钟内定位，不再被上游框架的大版本重构绑架。
7. **安全边界做硬、软边缘做轻**：凭证脱敏、能力白名单、Exec Auth 防注入、MCP Apps 沙箱 CSP、Sandbox 断网这五条红线寸步不让；其余低概率边缘场景保持代码直白简洁，让真实错误暴露并快速迭代。
8. **先跑通一个端到端标杆用例，再铺开功能面**：以**“开发并验证一个 Data Agent（Supervisor 委派 ACP 编码 + Data Agent 建 DAG + MCP 测试 + A2UI ECharts Dashboard 导出）”**作为全链路验收用例，所有重构工作只为这条主线服务。
