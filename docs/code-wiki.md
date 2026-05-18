# DeerFlow Code Wiki

> 项目名称：**DeerFlow**（深度探索与高效研究流 / Deep Exploration & Efficient Research Flow）
> 版本：2.0
> 许可证：MIT
> 仓库：https://github.com/bytedance/deer-flow

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 项目结构总览](#2-项目结构总览)
- [3. 后端核心架构](#3-后端核心架构)
  - [3.1 Gateway API 网关](#31-gateway-api-网关)
  - [3.2 deerflow-harness 包](#32-deerflow-harness-包)
  - [3.3 Agent 系统](#33-agent-系统)
  - [3.4 中间件系统](#34-中间件系统)
  - [3.5 子代理系统](#35-子代理系统)
  - [3.6 运行时与执行引擎](#36-运行时与执行引擎)
  - [3.7 沙箱系统](#37-沙箱系统)
  - [3.8 配置系统](#38-配置系统)
- [4. 前端核心架构](#4-前端核心架构)
  - [4.1 App Router 路由结构](#41-app-router-路由结构)
  - [4.2 核心业务逻辑层 (core/)](#42-核心业务逻辑层-core)
  - [4.3 AI 交互组件体系 (ai-elements/)](#43-ai-交互组件体系-ai-elements)
  - [4.4 工作区组件体系 (workspace/)](#44-工作区组件体系-workspace)
- [5. Skills 插件系统](#5-skills-插件系统)
  - [5.1 技能结构与元数据](#51-技能结构与元数据)
  - [5.2 技能生命周期](#52-技能生命周期)
  - [5.3 运行时注入机制](#53-运行时注入机制)
- [6. 部署与 CI/CD](#6-部署与-cicd)
  - [6.1 Docker 部署](#61-docker-部署)
  - [6.2 CI/CD 流水线](#62-cicd-流水线)
- [7. 前后端通信协议](#7-前后端通信协议)
- [8. 认证与授权](#8-认证与授权)
- [9. 项目运行方式](#9-项目运行方式)
- [10. 依赖关系图](#10-依赖关系图)

---

## 1. 项目概述

DeerFlow 是一个开源的 **Super Agent Harness（超级 Agent 框架）**，由字节跳动开发。它提供了一个完整的多 Agent 协作平台，集成了以下核心能力：

- **多 Agent 编排**：基于 LangGraph 框架的 Lead Agent + SubAgent 分层架构
- **丰富的中间件链**：19 个中间件覆盖记忆管理、沙箱审计、循环检测、Token 用量追踪等
- **可扩展的 Skills 插件系统**：18 个内置技能 + 用户自定义技能，通过 SKILL.md 声明式定义
- **多 IM 渠道集成**：飞书、钉钉、微信企业版、Telegram、Discord、Slack
- **沙箱执行环境**：本地沙箱 + Kubernetes 远程沙箱（provisioner）
- **长期记忆**：基于 LangGraph Store 的记忆管理系统
- **MCP 协议支持**：通过 MCP 服务器扩展工具能力
- **完整的前后端分离架构**：FastAPI 后端 + Next.js 前端

### 技术栈

| 层级 | 技术 |
|------|------|
| **后端语言** | Python >= 3.12 |
| **Web 框架** | FastAPI >= 0.115.0 |
| **Agent 编排** | LangGraph >= 1.1.9 |
| **前端语言** | TypeScript |
| **前端框架** | Next.js 16 + React 19 |
| **文档框架** | Nextra 4 |
| **UI 组件** | Radix UI + Tailwind CSS 4 + Motion |
| **包管理** | uv（Python）/ pnpm（前端） |
| **数据库** | SQLite（默认）/ PostgreSQL（可选） |
| **认证** | JWT + bcrypt + Double Submit Cookie CSRF |
| **流式传输** | SSE（Server-Sent Events） |

---

## 2. 项目结构总览

```
/workspace/
├── backend/                              # 后端服务（FastAPI + LangGraph）
│   ├── app/
│   │   ├── gateway/                      # API 网关层
│   │   │   ├── app.py                    # FastAPI 应用入口，中间件栈
│   │   │   ├── deps.py                   # 依赖注入（StreamBridge, Checkpointer, Store 等）
│   │   │   ├── services.py               # 运行生命周期服务
│   │   │   ├── auth/                     # 认证模块
│   │   │   │   ├── jwt.py                # JWT 令牌创建/解码
│   │   │   │   ├── local_provider.py     # 本地邮箱/密码认证
│   │   │   │   └── models.py             # User 模型
│   │   │   ├── routers/                  # API 路由
│   │   │   │   ├── agents.py             # Agent CRUD
│   │   │   │   ├── auth.py               # 认证端点
│   │   │   │   ├── threads.py            # 线程管理
│   │   │   │   ├── thread_runs.py        # 运行管理（SSE 流式）
│   │   │   │   ├── models.py             # 模型列表
│   │   │   │   ├── skills.py             # Skill 管理
│   │   │   │   ├── memory.py             # 记忆管理
│   │   │   │   ├── mcp.py                # MCP 配置
│   │   │   │   └── uploads.py            # 文件上传
│   │   │   └── authz.py                  # 权限控制装饰器
│   │   └── channels/                     # IM 渠道适配器
│   │       ├── feishu/                   # 飞书
│   │       ├── dingtalk/                 # 钉钉
│   │       ├── wecom/                    # 微信企业版
│   │       ├── telegram/                 # Telegram
│   │       ├── discord/                  # Discord
│   │       └── slack/                    # Slack
│   ├── packages/harness/                 # deerflow-harness 核心库
│   │   └── deerflow/
│   │       ├── agents/                   # Agent 工厂与中间件
│   │       ├── config/                   # 24 个配置模块
│   │       ├── runtime/                  # 运行时引擎
│   │       ├── sandbox/                  # 沙箱系统
│   │       ├── skills/                   # 技能管理系统
│   │       ├── subagents/                # 子代理系统
│   │       ├── tools/                    # 工具系统
│   │       ├── models/                   # 模型提供者
│   │       ├── mcp/                      # MCP 客户端
│   │       ├── memory/                   # 记忆管理
│   │       ├── guardrails/               # 护栏系统
│   │       ├── persistence/              # 持久化层
│   │       ├── tracing/                  # 追踪
│   │       ├── uploads/                  # 文件上传管理
│   │       └── community/                # 社区工具（搜索提供商）
│   ├── tests/                            # 约 130 个测试文件
│   ├── pyproject.toml
│   └── langgraph.json                    # LangGraph CLI 配置
├── frontend/                             # 前端（Next.js）
│   ├── src/
│   │   ├── app/                          # App Router 页面
│   │   ├── components/                   # React 组件
│   │   │   ├── ai-elements/              # AI 交互组件体系
│   │   │   ├── workspace/                # 工作区业务组件
│   │   │   ├── ui/                       # 通用 UI 组件库
│   │   │   └── landing/                  # 首页组件
│   │   ├── core/                         # 核心业务逻辑
│   │   │   ├── api/                      # API 通信基础设施
│   │   │   ├── agents/                   # Agent 管理
│   │   │   ├── threads/                  # 线程管理（核心）
│   │   │   ├── messages/                 # 消息处理工具
│   │   │   ├── auth/                     # 前端认证
│   │   │   ├── i18n/                     # 国际化
│   │   │   ├── settings/                 # 本地设置
│   │   │   ├── skills/                   # 技能管理
│   │   │   ├── memory/                   # 记忆管理
│   │   │   ├── models/                   # 模型管理
│   │   │   ├── uploads/                  # 文件上传
│   │   │   └── tasks/                    # 子任务管理
│   │   ├── hooks/                        # 通用 Hooks
│   │   ├── lib/                          # 工具函数
│   │   └── styles/                       # 全局样式
│   ├── tests/                            # E2E + 单元测试
│   └── package.json
├── skills/                               # 技能插件目录
│   ├── public/                           # 内置技能（18 个）
│   └── custom/                           # 用户自定义技能
├── docker/                               # Docker 部署配置
│   ├── docker-compose.yaml               # 生产环境
│   ├── docker-compose-dev.yaml           # 开发环境
│   ├── nginx/                            # Nginx 反向代理
│   └── provisioner/                      # K8s 沙箱供给器
├── docs/                                 # 项目文档
├── scripts/                              # 实用脚本
└── config.example.yaml                   # 配置模板（1091 行）
```

---

## 3. 后端核心架构

### 3.1 Gateway API 网关

**入口文件**：[app.py](file:///workspace/backend/app/gateway/app.py)

FastAPI 应用程序创建函数 `create_app()`，是后端服务的唯一入口。它构建了完整的中间件栈和路由注册。

#### 中间件栈（从上到下）

```
1. AuthMiddleware       -- JWT cookie 认证（fail-closed，默认拦截所有未认证请求）
2. CSRFMiddleware       -- Double Submit Cookie CSRF 保护（可配置白名单）
3. CORSMiddleware       -- CORS 跨域（可选，由 GATEWAY_CORS_ORIGINS 控制）
```

#### 完整路由表

| 前缀 | 路由模块 | 主要功能 |
|------|----------|----------|
| `/health` | app.py 内联 | 健康检查端点 |
| `/api/models` | [routers/models.py](file:///workspace/backend/app/gateway/routers/models.py) | 查询可用模型列表及详情 |
| `/api/mcp/config` | [routers/mcp.py](file:///workspace/backend/app/gateway/routers/mcp.py) | MCP 工具配置读写 |
| `/api/memory` | [routers/memory.py](file:///workspace/backend/app/gateway/routers/memory.py) | 用户记忆 CRUD、导入/导出 |
| `/api/skills` | [routers/skills.py](file:///workspace/backend/app/gateway/routers/skills.py) | 技能列表、启用/禁用、安装、自定义技能管理 |
| `/api/agents` | [routers/agents.py](file:///workspace/backend/app/gateway/routers/agents.py) | 自定义 Agent CRUD |
| `/api/threads` | [routers/threads.py](file:///workspace/backend/app/gateway/routers/threads.py) | 线程（会话）CRUD、状态管理、历史查询 |
| `/api/threads/{id}/runs` | [routers/thread_runs.py](file:///workspace/backend/app/gateway/routers/thread_runs.py) | 运行创建、流式 SSE、取消、消息/事件查询 |
| `/api/threads/{id}/uploads` | [routers/uploads.py](file:///workspace/backend/app/gateway/routers/uploads.py) | 文件上传、列表、删除 |
| `/api/threads/{id}/artifacts` | [routers/artifacts.py](file:///workspace/backend/app/gateway/routers/artifacts.py) | Artifact 文件读取 |
| `/api/threads/{id}/suggestions` | [routers/suggestions.py](file:///workspace/backend/app/gateway/routers/suggestions.py) | AI 建议生成 |
| `/api/runs` | [routers/runs.py](file:///workspace/backend/app/gateway/routers/runs.py) | 跨线程运行接口 |
| `/api/assistants` | [routers/assistants_compat.py](file:///workspace/backend/app/gateway/routers/assistants_compat.py) | LangGraph SDK 兼容接口 |
| `/api/v1/auth` | [routers/auth.py](file:///workspace/backend/app/gateway/routers/auth.py) | 登录、注册、登出、密码修改、OAuth |
| `/api/channels` | [routers/channels.py](file:///workspace/backend/app/gateway/routers/channels.py) | IM 频道管理 |

#### 核心服务

**`start_run()`** [services.py](file:///workspace/backend/app/gateway/services.py)：运行生命周期的入口函数，执行流程：

1. 解析请求体中的 `assistant_id`，确定使用的 Agent 类型
2. 通过 `resolve_agent_factory()` 获取 Agent 工厂函数（默认 `make_lead_agent`）
3. 构建 `RunnableConfig`，注入 `agent_name`、`model_name`、`thinking_enabled` 等运行时参数
4. 调用 `normalize_input()` 转换消息格式
5. 调用 `merge_run_context_overrides()` 合并上下文覆盖
6. 调用 `inject_authenticated_user_context()` 注入用户上下文
7. 通过 `StreamBridge` 创建 SSE 事件管道
8. 启动后台 `run_agent()` asyncio task
9. 返回 SSE 消费者生成器，流式推送事件到客户端

#### 依赖注入

**`deps.py`** [deps.py](file:///workspace/backend/app/gateway/deps.py) 管理 `app.state` 上的单例：

- `stream_bridge` — SSE 事件管道工厂
- `checkpointer` — LangGraph 检查点（状态持久化）
- `store` — LangGraph Store（记忆存储）
- `run_store` — RunRecord 持久化
- `run_event_store` — 运行事件存储
- `feedback_repo` — 用户反馈存储
- `thread_store` — 线程元数据存储
- `run_manager` — 运行管理器（并发控制）
- `local_provider` — 本地认证提供者

---

### 3.2 deerflow-harness 包

**位置**：[packages/harness/deerflow/](file:///workspace/backend/packages/harness/deerflow/)

这是整个系统的核心库，约 110+ 个源文件，分布在 18 个顶级子目录中。

#### 目录总览

| 子目录 | 说明 |
|--------|------|
| `agents/` | Agent 工厂（`make_lead_agent`）、Agent 状态、中间件链（19 个中间件） |
| `runtime/` | 运行时引擎：运行管理、StreamBridge 事件管道、Checkpointer、Store、RunJournal 回调 |
| `config/` | 24 个配置模块，覆盖所有子系统的配置模型 |
| `sandbox/` | 沙箱抽象基类 + 本地沙箱实现 + 沙箱工具（bash、文件操作等） |
| `tools/` | 工具系统：`get_available_tools()` 工具加载主入口 + 内置工具 |
| `subagents/` | 子代理系统：注册表、执行引擎、内置子代理（general-purpose / bash） |
| `skills/` | 技能管理系统：存储抽象、解析器、安装器、安全扫描、工具策略 |
| `models/` | 模型提供者：工厂 + Claude/OpenAI/DeepSeek/Gemini/等适配 |
| `mcp/` | MCP 协议客户端：缓存、连接管理、工具加载 |
| `memory/` | 记忆管理：队列、存储、更新器、提取提示 |
| `guardrails/` | 护栏系统：抽象基类 + 内置 Allowlist 实现 |
| `persistence/` | 持久化层：用户、线程元数据、运行记录、反馈等 |
| `tracing/` | 可观测性：Langfuse 追踪集成 |
| `community/` | 社区贡献工具：Tavily/Serper/Jina/Exa 等搜索提供商 |
| `uploads/` | 上传文件管理器 |
| `utils/` | 工具函数：文件转换、网络、可读性、时间 |
| `reflection/` | 反射工具：动态类/变量解析 |
| `client.py` | 嵌入式 Python 客户端 `DeerFlowClient` |

---

### 3.3 Agent 系统

Agent 系统采用 **分层架构**，核心文件位于 [agents/](file:///workspace/backend/packages/harness/deerflow/agents/)。

#### Agent 类型

| Agent 类型 | 说明 | 定义位置 |
|-----------|------|----------|
| **Lead Agent** | 主 Agent，用户唯一交互入口 | [lead_agent/agent.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/agent.py) |
| **Bootstrap Agent** | 初始化模式，用于创建自定义 Agent | lead_agent/agent.py#L413-L427 |
| **Custom Agent** | 基于 `config.yaml` + `SOUL.md` 配置的定制化 Agent | [config/agents_config.py](file:///workspace/backend/packages/harness/deerflow/config/agents_config.py) |
| **Sub-Agent** | 由 Lead Agent 通过 `task` 工具调用的子代理 | [subagents/](file:///workspace/backend/packages/harness/deerflow/subagents/) |

#### 核心工厂函数

**`make_lead_agent()`** [agent.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/agent.py)

LangGraph Graph 工厂函数，兼容 LangGraph Server 协议签名 `(config: RunnableConfig)`。

执行流程：

1. **解析运行时配置**：从 `RunnableConfig` 中提取 `model_name`、`thinking_enabled`、`is_plan_mode`、`subagent_enabled`、`agent_name` 等参数
2. **加载 Agent 配置**：如果指定了 `agent_name`，通过 `load_agent_config()` 加载自定义 Agent 的 skills/tool_groups
3. **解析模型名称**：按优先级决策（请求参数 > Agent 配置 > 全局默认）
4. **构建中间件链**：调用 `_build_middlewares()` 组装 19 个中间件
5. **加载技能**：通过 `prime_enabled_skills_cache()` 预热技能缓存
6. **构建提示词**：调用 `apply_prompt_template()` 生成系统提示词
7. **创建 Agent**：调用 `create_agent()` 创建最终的 `CompiledStateGraph`

**`create_deerflow_agent()`** [factory.py](file:///workspace/backend/packages/harness/deerflow/agents/factory.py)

纯参数工厂函数，供 SDK 用户直接使用：

```python
def create_deerflow_agent(
    model: BaseChatModel,
    tools: list[BaseTool] | None = None,
    *,
    system_prompt: str | None = None,
    middleware: list[AgentMiddleware] | None = None,
    features: RuntimeFeatures | None = None,
    extra_middleware: list[AgentMiddleware] | None = None,
    plan_mode: bool = False,
    state_schema: type | None = None,
    checkpointer: BaseCheckpointSaver | None = None,
    name: str = "default",
) -> CompiledStateGraph:
```

#### 状态定义

**`ThreadState`** [thread_state.py](file:///workspace/backend/packages/harness/deerflow/agents/thread_state.py)

```python
class ThreadState(TypedDict):
    messages: list[BaseMessage]
    thread_data: ThreadDataState        # 线程上下文（路径、用户ID等）
    sandbox: SandboxState               # 沙箱状态（sandbox_id、ready 标志）
    runtime: RuntimeFeatures            # 运行时特性标志
    next: Annotated[str, Next]          # 下一步路由（由 @Next/@Prev 管理）
```

#### 自定义 Agent 系统

**`AgentConfig`** [agents_config.py](file:///workspace/backend/packages/harness/deerflow/config/agents_config.py)

```python
class AgentConfig(BaseModel):
    name: str
    description: str | None = None
    model: str | None = None          # 覆盖默认模型
    tool_groups: list[str] | None = None  # None=全部，[]=无，["group1"]=仅指定
    skills: list[str] | None = None   # None=全部，[]=禁用，["skill1"]=仅指定
    soul: str | None = None           # SOUL.md 内容（人设）
```

存储在 `{base_dir}/users/{user_id}/agents/{name}/` 目录下，通过 REST API `/api/agents` 进行 CRUD 管理。

---

### 3.4 中间件系统

中间件系统是 DeerFlow 的核心架构模式。每个中间件遵循 `before_agent` → `after_model` → `after_agent` 生命周期，支持 `@Next/@Prev` 定位装饰器。

#### 中间件列表（按执行顺序）

| 顺序 | 中间件 | 文件 | 职责 |
|------|--------|------|------|
| 1 | **ThreadDataMiddleware** | [thread_data_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/thread_data_middleware.py) | 注入线程工作空间路径、thread_id |
| 2 | **UploadsMiddleware** | [uploads_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/uploads_middleware.py) | 注入上传文件上下文（路径映射） |
| 3 | **SandboxMiddleware** | [sandbox_middleware.py](file:///workspace/backend/packages/harness/deerflow/sandbox/middleware.py) | 沙箱生命周期管理（lazy/eager 初始化） |
| 4 | **DanglingToolCallMiddleware** | [dangling_tool_call_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/dangling_tool_call_middleware.py) | 修复缺失的 ToolMessage |
| 5 | **LLMErrorHandlingMiddleware** | [llm_error_handling_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/llm_error_handling_middleware.py) | LLM 调用错误处理 |
| 6 | **GuardrailMiddleware** | [guardrails/middleware.py](file:///workspace/backend/packages/harness/deerflow/guardrails/middleware.py) | 护栏检查（可选） |
| 7 | **SandboxAuditMiddleware** | [sandbox_audit_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/sandbox_audit_middleware.py) | 沙箱操作审计日志 |
| 8 | **ToolErrorHandlingMiddleware** | [tool_error_handling_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/tool_error_handling_middleware.py) | 工具执行异常捕获与重试 |
| 9 | **DynamicContextMiddleware** | [dynamic_context_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/dynamic_context_middleware.py) | 注入当前日期、用户记忆 |
| 10 | **SummarizationMiddleware** | [summarization_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/summarization_middleware.py) | 对话摘要压缩（可选） |
| 11 | **TodoMiddleware** | [todo_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/todo_middleware.py) | 任务追踪（plan_mode 时启用） |
| 12 | **TitleMiddleware** | [title_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/title_middleware.py) | 自动生成对话标题 |
| 13 | **MemoryMiddleware** | [memory_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/memory_middleware.py) | 记忆提取与持久化 |
| 14 | **TokenUsageMiddleware** | [token_usage_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/token_usage_middleware.py) | Token 用量追踪与上报 |
| 15 | **ViewImageMiddleware** | [view_image_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/view_image_middleware.py) | 视觉模型支持（图片理解） |
| 16 | **DeferredToolFilterMiddleware** | [deferred_tool_filter_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/deferred_tool_filter_middleware.py) | 延迟工具过滤 |
| 17 | **SubagentLimitMiddleware** | [subagent_limit_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/subagent_limit_middleware.py) | 子代理并发限制 |
| 18 | **LoopDetectionMiddleware** | [loop_detection_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/loop_detection_middleware.py) | 死循环检测与中断 |
| 19 | **ClarificationMiddleware** | [clarification_middleware.py](file:///workspace/backend/packages/harness/deerflow/agents/middlewares/clarification_middleware.py) | 澄清请求拦截（始终在最后） |

#### 中间件构建

**`_build_middlewares()`** 在 [agent.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/agent.py#L240-L318) 中实现：

1. 调用 `build_lead_runtime_middlewares()` 构建基础层（1-8）
2. 根据配置条件性添加额外层（9-19）
3. 对 Custom Agent 应用技能/工具组白名单过滤
4. 对 subagent 调用 `build_subagent_runtime_middlewares()` 构建简化版中间件链

---

### 3.5 子代理系统

**位置**：[subagents/](file:///workspace/backend/packages/harness/deerflow/subagents/)

子代理系统允许 Lead Agent 通过 `task` 工具委托任务给专门的子代理。

#### 核心类

**`SubagentConfig`** [config.py](file:///workspace/backend/packages/harness/deerflow/subagents/config.py)
```python
class SubagentConfig(BaseModel):
    name: str
    description: str
    model: str | None = None
    max_iterations: int = 40
    max_execution_time: int = 600        # 秒
    system_prompt: str | None = None
    tools: list[str] | None = None
    temperature: float = 0.0
```

**`SubagentExecutor`** [executor.py](file:///workspace/backend/packages/harness/deerflow/subagents/executor.py)
- 使用独立的 `create_agent()` 创建子代理实例
- 通过 `asyncio.run()` 或隔离事件循环执行
- 同步模式：`execute()` — 阻塞等待结果
- 异步模式：`execute_async()` — 返回 asyncio.Task

**`SubagentRegistry`** [registry.py](file:///workspace/backend/packages/harness/deerflow/subagents/registry.py)
- 管理内置子代理注册表（`BUILTIN_SUBAGENTS`）
- 支持从 `config.yaml` 的 `custom_agents` 加载自定义子代理
- 允许通过同名配置覆盖内置子代理

#### 内置子代理

| 子代理 | 定义位置 | 说明 |
|--------|----------|------|
| **general-purpose** | [builtins/general_purpose.py](file:///workspace/backend/packages/harness/deerflow/subagents/builtins/general_purpose.py) | 通用子代理，可访问沙箱文件操作 |
| **bash** | [builtins/bash_agent.py](file:///workspace/backend/packages/harness/deerflow/subagents/builtins/bash_agent.py) | 专门执行 bash 命令的子代理 |

---

### 3.6 运行时与执行引擎

**位置**：[runtime/](file:///workspace/backend/packages/harness/deerflow/runtime/)

#### 运行管理器

**`RunManager`** [runs/manager.py](file:///workspace/backend/packages/harness/deerflow/runtime/runs/manager.py)

运行注册表，管理所有活跃运行：
- `create_or_reject()` — 原子化创建运行，支持三种多任务策略（`reject`/`interrupt`/`rollback`）
- `cancel()` — 设置 abort_event + 取消 asyncio task
- `list_by_thread()` — 列出线程的所有运行记录

#### 核心执行函数

**`run_agent()`** [runs/worker.py](file:///workspace/backend/packages/harness/deerflow/runtime/runs/worker.py)

执行流水线：

```
1. 标记运行状态为 running
2. 快照 pre-run checkpoint（用于回滚恢复）
3. 发布 metadata 事件到 StreamBridge
4. 构建 LangGraph Runtime 并注入 runtime context
5. 附加 RunJournal 回调处理器
6. 调用 agent_factory(config) 创建 agent 实例
7. 调用 agent.astream() 驱动执行
8. 处理多种 stream_mode（values / messages / updates / custom）
9. 管理中断（abort/rollback）和 checkpoint 回滚
10. finally: 刷新 journal，同步 title，更新 thread_meta 状态
```

#### StreamBridge 事件管道

**位置**：[runtime/stream_bridge/](file:///workspace/backend/packages/harness/deerflow/runtime/stream_bridge/)

生产者-消费者解耦层：

- **`StreamBridge`**（抽象基类）：`publish()`、`publish_end()`、`subscribe()`、`cleanup()`
- **`MemoryStreamBridge`**：基于 `asyncio.Queue` 的内存实现
- **`StreamEvent`**：`{id, event, data}` 三元组
- `HEARTBEAT_SENTINEL` / `END_SENTINEL` — 流结束和心跳信号

#### RunJournal 回调处理器

**`RunJournal`** [runtime/journal.py](file:///workspace/backend/packages/harness/deerflow/runtime/journal.py)

继承 `BaseCallbackHandler`，通过 LangChain 回调系统捕获运行事件：
- `on_chat_model_start` / `on_llm_end` — LLM 调用事件
- `on_tool_end` — 工具执行事件
- Token 用量累计（按调用方区分：`lead_agent` / `subagent:*` / `middleware:*`）
- 缓冲区批量持久化到 `RunEventStore`
- `get_completion_data()` — 返回运行完成数据

#### 序列化

**`serialize()`** [runtime/serialization.py](file:///workspace/backend/packages/harness/deerflow/runtime/serialization.py)

模式感知的 LangChain/LangGraph 对象标准化序列化：
- `serialize_lc_object()` — 递归序列化（Pydantic v2/v1 兼容）
- `serialize_channel_values()` — 清理 `__pregel_*` 内部键
- 三种模式：`messages` / `values` / 其他

#### Checkpointer

**位置**：[runtime/checkpointer/](file:///workspace/backend/packages/harness/deerflow/runtime/checkpointer/)

LangGraph 检查点实现，提供状态持久化：
- 支持 SQLite（默认）和 PostgreSQL（可选）
- `make_checkpointer()` — 工厂函数，在 `langgraph.json` 中注册
- 异步 API 支持并发访问

---

### 3.7 沙箱系统

**位置**：[sandbox/](file:///workspace/backend/packages/harness/deerflow/sandbox/)

沙箱为 Agent 提供隔离的文件系统和命令执行环境。

#### 沙箱抽象基类

**`Sandbox`** [sandbox.py](file:///workspace/backend/packages/harness/deerflow/sandbox/sandbox.py)

```python
class Sandbox(ABC)
    execute_command(command)    -> str              # 执行 bash 命令
    read_file(path)             -> str              # 读取文件
    write_file(path, content)   -> None             # 写入文件
    list_dir(path, max_depth)   -> list[str]        # 列出目录
    glob(path, pattern)         -> tuple[list, bool] # 通配符搜索
    grep(path, pattern)         -> tuple[list, bool] # 内容搜索
    update_file(path, content)  -> None             # 更新文件
```

#### 本地沙箱

**`LocalSandbox`** [local/local_sandbox.py](file:///workspace/backend/packages/harness/deerflow/sandbox/local/local_sandbox.py)

基于本地文件系统的沙箱实现。使用 `thread_data.workspace_path` 作为沙箱根目录。

#### 沙箱提供者

**`SandboxProvider`** [sandbox_provider.py](file:///workspace/backend/packages/harness/deerflow/sandbox/sandbox_provider.py)

```python
(ABC)
    acquire(thread_id)          -> sandbox_id       # 获取沙箱
    get(sandbox_id)             -> Sandbox | None   # 获取沙箱实例
    release(sandbox_id)         -> None             # 释放沙箱
```

单例管理：`get_sandbox_provider()` / `reset_sandbox_provider()` / `shutdown_sandbox_provider()`

#### 沙箱工具（7 个）

| 工具 | 函数 | 说明 |
|------|------|------|
| `bash` | [tools.py#bash_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 执行 bash 命令，含安全验证和虚拟路径替换 |
| `ls` | [tools.py#ls_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 列出目录结构（树形，2 层深度） |
| `glob` | [tools.py#glob_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 通配符文件搜索 |
| `grep` | [tools.py#grep_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 文件内容正则搜索 |
| `read` | [tools.py#read_file_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 读取文件内容（支持行范围） |
| `write` | [tools.py#write_file_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 创建/写入文件 |
| `str_replace_editor` | [tools.py#str_replace_tool](file:///workspace/backend/packages/harness/deerflow/sandbox/tools.py) | 文件内容查找替换 |

每个工具都使用装饰器 `ensure_sandbox_initialized()` 实现延迟初始化。

---

### 3.8 配置系统

**位置**：[config/](file:///workspace/backend/packages/harness/deerflow/config/)

包含 24 个配置模块，核心配置模型 `AppConfig` 在 [app_config.py](file:///workspace/backend/packages/harness/deerflow/config/app_config.py) 中定义。

#### AppConfig 主配置

```python
class AppConfig(BaseModel):
    log_level: str
    models: list[ModelConfig]              # 可用模型列表
    sandbox: SandboxConfig                  # 沙箱配置
    tools: list[ToolConfig]                # 工具注册
    tool_groups: list[ToolGroupConfig]     # 工具分组
    skills: SkillsConfig                   # 技能系统
    extensions: ExtensionsConfig           # MCP 服务器 + 技能状态
    memory: MemoryConfig                   # 记忆子系统
    title: TitleConfig                     # 自动标题生成
    summarization: SummarizationConfig     # 对话摘要
    loop_detection: LoopDetectionConfig    # 循环检测
    guardrails: GuardrailsConfig           # 护栏
    subagents: SubagentsAppConfig          # 子代理
    acp_agents: dict[str, ACPAgentConfig]  # ACP 兼容代理
    # ... 更多配置
```

#### 关键配置模块

| 模块 | 类 | 说明 |
|------|---|------|
| [model_config.py](file:///workspace/backend/packages/harness/deerflow/config/model_config.py) | `ModelConfig` | 模型名称、提供者、API Key、支持的特性（thinking/vision 等） |
| [tool_config.py](file:///workspace/backend/packages/harness/deerflow/config/tool_config.py) | `ToolConfig`, `ToolGroupConfig` | 工具注册（name + group + use 变量路径） |
| [sandbox_config.py](file:///workspace/backend/packages/harness/deerflow/config/sandbox_config.py) | `SandboxConfig` | 沙箱提供者选择、超时、资源限制 |
| [subagents_config.py](file:///workspace/backend/packages/harness/deerflow/config/subagents_config.py) | `SubagentsAppConfig` | 子代理启用/禁用、内置/自定义配置 |
| [memory_config.py](file:///workspace/backend/packages/harness/deerflow/config/memory_config.py) | `MemoryConfig` | 记忆存储路径、更新策略 |
| [extensions_config.py](file:///workspace/backend/packages/harness/deerflow/config/extensions_config.py) | `ExtensionsConfig` | MCP 服务器配置、技能启用/禁用状态 |
| [paths.py](file:///workspace/backend/packages/harness/deerflow/config/paths.py) | `Paths` | 虚拟路径系统（workspace/uploads/outputs） |

---

## 4. 前端核心架构

### 4.1 App Router 路由结构

**位置**：[frontend/src/app/](file:///workspace/frontend/src/app/)

#### 路由分组

| 路由 | 页面 | 鉴权策略 | 说明 |
|------|------|----------|------|
| `/` | [page.tsx](file:///workspace/frontend/src/app/page.tsx) | 无需鉴权 | Landing Page 首页 |
| `/(auth)/login` | [login/page.tsx](file:///workspace/frontend/src/app/(auth)/login/page.tsx) | 已登录→重定向到 workspace | 登录/注册 |
| `/(auth)/setup` | [setup/page.tsx](file:///workspace/frontend/src/app/(auth)/setup/page.tsx) | 仅首次使用 | 系统初始化设置 |
| `/workspace` | [workspace/layout.tsx](file:///workspace/frontend/src/app/workspace/layout.tsx) | SSR 鉴权守卫 | 工作区父布局 |
| `/workspace/chats/new` | [chats/page.tsx](file:///workspace/frontend/src/app/workspace/chats/page.tsx) | 需要 AuthProvider | 新建聊天 |
| `/workspace/chats/[thread_id]` | [chats/[thread_id]/page.tsx](file:///workspace/frontend/src/app/workspace/chats/[thread_id]/page.tsx) | 需要 AuthProvider | 聊天会话 |
| `/workspace/agents` | [agents/page.tsx](file:///workspace/frontend/src/app/workspace/agents/page.tsx) | 需要 AuthProvider | Agent 列表 |
| `/workspace/agents/new` | [agents/new/page.tsx](file:///workspace/frontend/src/app/workspace/agents/new/page.tsx) | 需要 AuthProvider | 创建 Agent |
| `/[lang]/docs` | docs/[[...mdxPath]]/page.tsx | 无需鉴权 | 文档页面（中/英 MDX） |
| `/blog` | blog/ 下多个页面 | 无需鉴权 | 博客/发布说明 |

#### 认证布局

**`workspace/layout.tsx`** — SSR 鉴权守卫，调用 `getServerSideUser()` 返回标签联合体：

| AuthResult 类型 | 处理方式 |
|-----------------|----------|
| `authenticated` | 渲染 `WorkspaceContent`（内含 AuthProvider + QueryClientProvider + SidebarProvider） |
| `needs_setup` / `system_setup_required` | 重定向到 `/setup` |
| `unauthenticated` | 重定向到 `/login`（保留当前路径用于回跳） |
| `gateway_unavailable` | 显示"服务不可用"页面 |
| `config_error` | 抛出错误 |

#### 根布局

**`layout.tsx`** — 使用 `ThemeProvider`（class 模式暗黑切换）+ `I18nProvider`（国际化上下文）包裹所有子页面。服务端通过 `detectLocaleServer()` 检测初始语言。

---

### 4.2 核心业务逻辑层 (core/)

**位置**：[frontend/src/core/](file:///workspace/frontend/src/core/)

#### API 通信基础设施

| 模块 | 文件 | 说明 |
|------|------|------|
| **API Client** | [api/api-client.ts](file:///workspace/frontend/src/core/api/api-client.ts) | 封装 `@langchain/langgraph-sdk` 的 Client，自动注入 CSRF Token |
| **Fetcher** | [api/fetcher.ts](file:///workspace/frontend/src/core/api/fetcher.ts) | 自定义 fetch 包装器，自动 `credentials: include` + CSRF 头 |
| **Config** | [config/index.ts](file:///workspace/frontend/src/core/config/index.ts) | 后端 URL 配置（`getBackendBaseURL()` / `getLangGraphBaseURL()`） |
| **Stream Mode** | [api/stream-mode.ts](file:///workspace/frontend/src/core/api/stream-mode.ts) | 流模式参数治理过滤 |

#### 线程管理（核心模块）

**`useThreadStream()`** [threads/hooks.ts](file:///workspace/frontend/src/core/threads/hooks.ts) — 最核心、最复杂的 Hook：

- 使用 LangGraph SDK 的 `useStream` 管理实时流式连接
- 管理乐观消息（发送后立即显示在 UI 中）
- 管理文件上传与状态更新
- 处理历史消息加载（通过 REST API 逐页加载过往 Run 的消息）
- 消息去重（`dedupeMessagesByIdentity()`）
- 消息合并（历史 + 实时流 + 乐观消息）
- 子任务（Subtask）状态更新
- 监听自定义事件（`llm_retry`、`task_running`）
- 会话摘要事件处理
- 自动更新会话标题到缓存

**`useThreads()`** — 线程列表查询（分页、排序、字段选择）

**消息分组工具** [messages/utils.ts](file:///workspace/frontend/src/core/messages/utils.ts)：
- `getMessageGroups()` — 按语义分组为 `HumanMessageGroup | AssistantMessageGroup | AssistantProcessingGroup | ...`
- `extractContentFromMessage()` — 提取文本内容
- `extractReasoningContentFromMessage()` — 提取推理/思考内容
- `hasReasoning()` / `hasToolCalls()` / `hasContent()` / `isHiddenFromUIMessage()` — 消息类型判断

#### 其他核心模块

| 模块 | 文件 | 功能 |
|------|------|------|
| **Agent 管理** | [agents/](file:///workspace/frontend/src/core/agents/) | Agent CRUD API + React Query hooks |
| **模型管理** | [models/](file:///workspace/frontend/src/core/models/) | 模型列表查询，支持 thinking/reasoning_effort 特性检测 |
| **技能管理** | [skills/](file:///workspace/frontend/src/core/skills/) | 技能列表、启用/禁用、安装 |
| **记忆管理** | [memory/](file:///workspace/frontend/src/core/memory/) | 记忆事实 CRUD、导入/导出 |
| **MCP 管理** | [mcp/](file:///workspace/frontend/src/core/mcp/) | MCP 工具配置 |
| **文件上传** | [uploads/](file:///workspace/frontend/src/core/uploads/) | multipart/form-data 上传、列表、删除 |
| **设置系统** | [settings/](file:///workspace/frontend/src/core/settings/) | 基于 localStorage + 发布/订阅模式的状态管理 |
| **国际化** | [i18n/](file:///workspace/frontend/src/core/i18n/) | 中英文翻译（通过 Cookie 持久化语言偏好） |
| **认证** | [auth/](file:///workspace/frontend/src/core/auth/) | Cookie 认证 + AuthProvider Context + SSR 鉴权 |
| **子任务** | [tasks/](file:///workspace/frontend/src/core/tasks/) | 基于 React Context 的子任务状态管理 |

---

### 4.3 AI 交互组件体系 (ai-elements/)

**位置**：[frontend/src/components/ai-elements/](file:///workspace/frontend/src/components/ai-elements/)

这是一个高度可组合的 AI 交互 UI 组件库，遵循"原生组件化"设计模式。

| 组件体系 | 文件 | 说明 |
|----------|------|------|
| **PromptInput** | [prompt-input.tsx](file:///workspace/frontend/src/components/ai-elements/prompt-input.tsx) | 80+ 子组件：智能文本区域（Enter/Shift+Enter）、附件拖放/粘贴、提交状态、语音输入、全局拖放等 |
| **Message** | [message.tsx](file:///workspace/frontend/src/components/ai-elements/message.tsx) | 20+ 子组件：Message、MessageContent、MessageActions、MessageBranch（分支对话 UI）、MessageResponse（流式渲染）等 |
| **ModelSelector** | [model-selector.tsx](file:///workspace/frontend/src/components/ai-elements/model-selector.tsx) | 15+ 子组件：Dialog 容器、搜索过滤、60+ 模型提供商 Logo |
| **其他组件** | 多个文件 | Conversation（对话容器）、Suggestion（建议按钮）、CodeBlock（代码高亮）、Reasoning（推理过程）、ChainOfThought（思维链）、Artifact、Canvas、Task 等 |

---

### 4.4 工作区组件体系 (workspace/)

**位置**：[frontend/src/components/workspace/](file:///workspace/frontend/src/components/workspace/)

| 组件 | 文件 | 说明 |
|------|------|------|
| **ChatBox** | [chats/chat-box.tsx](file:///workspace/frontend/src/components/workspace/chats/chat-box.tsx) | 聊天面板容器，使用 `ResizablePanelGroup` 实现左右分栏（聊天区 + Artifact 面板） |
| **InputBox** | [input-box.tsx](file:///workspace/frontend/src/components/workspace/input-box.tsx) | 核心输入框：模型选择、模式切换（Flash/Thinking/Pro/Ultra）、reasoning_effort 选择、AI 建议生成 |
| **MessageList** | [messages/message-list.tsx](file:///workspace/frontend/src/components/workspace/messages/message-list.tsx) | 消息列表渲染：按类型分组渲染、历史消息懒加载（IntersectionObserver）、Token 使用量显示 |
| **WorkspaceSidebar** | [workspace-sidebar.tsx](file:///workspace/frontend/src/components/workspace/workspace-sidebar.tsx) | 可折叠侧边栏：新建聊天按钮、导航菜单、最近聊天列表、用户菜单 |
| **Settings** | [settings/](file:///workspace/frontend/src/components/workspace/settings/) | 设置页面体系：账户、外观、通知、Memory、Skill、工具设置 |
| **AgentGallery** | [agents/](file:///workspace/frontend/src/components/workspace/agents/) | Agent 卡片列表和画廊视图 |

---

## 5. Skills 插件系统

### 5.1 技能结构与元数据

每个技能是一个目录，核心文件是 **SKILL.md**（YAML frontmatter + Markdown body）。

#### 元数据字段

```yaml
---
name: deep-research                # 必需：技能标识符（hyphen-case）
description: >-                    # 必需：技能描述（AI 根据它匹配用户请求）
  Use this skill for ANY question requiring web research...
license: MIT                       # 可选：许可证
allowed-tools:                     # 可选：允许的工具白名单
  - web_search
  - read_file
compatibility:                     # 可选：兼容性声明
  nodejs: ">=18.0.0"
version: 1.0.0                     # 可选：版本号
author: DeerFlow                   # 可选：作者
metadata:                          # 可选：自定义元数据
  category: research
---
```

#### 目录约定

| 子目录 | 用途 | 运行时路径 |
|--------|------|-----------|
| `references/` | 参考文档/配置指南 | `/mnt/skills/public/<name>/references/` |
| `templates/` | 输出模板 | `/mnt/skills/public/<name>/templates/` |
| `scripts/` | 可执行脚本 | `/mnt/skills/public/<name>/scripts/` |
| `assets/` | 静态资源 | `/mnt/skills/public/<name>/assets/` |

#### 内置技能列表（18 个）

| 技能 | 说明 | 关键文件 |
|------|------|----------|
| `academic-paper-review` | 学术论文审阅 | SKILL.md |
| `bootstrap` | 系统引导配置 | SKILL.md + templates + references |
| `chart-visualization` | 图表可视化（26 种图表类型） | SKILL.md + references + scripts/generate.js |
| `claude-to-deerflow` | Claude Code 集成 | SKILL.md + scripts/chat.sh |
| `code-documentation` | 代码文档生成 | SKILL.md |
| `consulting-analysis` | 咨询分析 | SKILL.md |
| `data-analysis` | 数据分析 | SKILL.md + scripts/analyze.py |
| `deep-research` | 深度网络研究 | SKILL.md |
| `find-skills` | 技能搜索与安装 | SKILL.md + scripts/install-skill.sh |
| `frontend-design` | 前端 UI 设计 | SKILL.md |
| `github-deep-research` | GitHub 深度研究 | SKILL.md + scripts/github_api.py |
| `image-generation` | 图片生成 | SKILL.md + scripts/generate.py |
| `newsletter-generation` | 新闻通讯生成 | SKILL.md |
| `podcast-generation` | 播客生成 | SKILL.md + scripts/generate.py |
| `ppt-generation` | PPT 生成 | SKILL.md + scripts/generate.py |
| `skill-creator` | 元技能：创建/评估其他技能 | SKILL.md + 多个 agents/references/scripts |
| `surprise-me` | 惊喜技能 | SKILL.md |
| `systematic-literature-review` | 系统文献综述 | SKILL.md + scripts + templates |

### 5.2 技能生命周期

```
[发现] → SkillsConfig 解析技能根路径
   ↓
[加载] → SkillStorage.load_skills() → 遍历 public/ + custom/ 目录
   ↓           ↓
        parse_skill_file()   ← 解析 YAML frontmatter
   ↓
[状态合并] → ExtensionsConfig → is_skill_enabled()
   ↓
[缓存] → _enabled_skills_cache（后台异步线程预热）
   ↓
[注入] → get_skills_prompt_section() → 生成 <skill_system> XML 块
   ↓
[执行] → AI 匹配用户请求 → read_file(SKILL.md) → 遵循工作流
   ↓
[演化]（可选）→ skill_manage_tool → create/edit/patch → 安全扫描 → 刷新缓存
   ↓
[安装]（外部 .skill）→ POST /api/skills/install → 解压→验证→扫描→部署
```

### 5.3 运行时注入机制

在 [prompt.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/prompt.py) 中，技能系统提示通过 `get_skills_prompt_section()` 注入到系统提示词：

```xml
<skill_system>
You have access to skills that provide optimized workflows for specific tasks.

**Progressive Loading Pattern:**
1. When a user query matches a skill's use case, immediately call `read_file`
   on the skill's main file
2. Read and understand the skill's workflow and instructions
3. Load referenced resources only when needed
4. Follow the skill's instructions precisely

**Skills are located at:** /mnt/skills

<available_skills>
    <skill>
        <name>deep-research</name>
        <description>Use this skill for web research...</description>
        <location>/mnt/skills/public/deep-research/SKILL.md</location>
    </skill>
    ...
</available_skills>
</skill_system>
```

关键设计：
- **渐进式加载**：SKILL.md 正文约 500 行，辅助文件按需读取
- **脚本不直接读取**：AI 通过 SKILL.md 了解如何调用脚本（传参方式），而非读取脚本源码
- **实时生效**：技能启用/禁用状态通过 `extensions_config.json` 文件管理，修改后无需重启即可生效

---

## 6. 部署与 CI/CD

### 6.1 Docker 部署

#### 生产环境

**配置文件**：[docker-compose.yaml](file:///workspace/docker/docker-compose.yaml)

| 服务 | 镜像/构建 | 端口 | 说明 |
|------|-----------|------|------|
| `nginx` | nginx:alpine | 2026 | 反向代理，路径路由，SSE 支持 |
| `frontend` | frontend/Dockerfile → prod | - | Next.js 生产服务器 |
| `gateway` | backend/Dockerfile → runtime | 8001 | FastAPI Gateway（4 workers） |
| `provisioner` | docker/provisioner/ | 8002 | （可选）K8s 沙箱管理 |

关键配置：
- **DooD 模式**（Docker-outside-of-Docker）：`/var/run/docker.sock` 挂载到 gateway 容器
- **CLI 认证目录**：`~/.claude` 和 `~/.codex` 目录绑定到 gateway 容器
- **配置文件**：`config.yaml`（只读）、`extensions_config.json`（只读）
- **技能目录**：`skills/` 只读挂载

#### 开发环境

**配置文件**：[docker-compose-dev.yaml](file:///workspace/docker/docker-compose-dev.yaml)

- 使用 `target: dev` 构建阶段
- 源码热挂载（`frontend/src/` + `backend/`）
- Gateway 使用 `dev-entrypoint.sh` 启动脚本（自动 `uv sync` + .venv 自愈）
- uv cache 持久化卷（避免 macOS 符号链接问题）
- 独立子网 `192.168.200.0/24`

#### Nginx 路由

**配置文件**：[nginx.conf](file:///workspace/docker/nginx/nginx.conf)

| 路径 | 代理到 | 说明 |
|------|--------|------|
| `/api/langgraph/*` | gateway:8001 | LangGraph SDK（路径重写） |
| `/api/models`, `/api/memory`, `/api/mcp` 等 | gateway:8001 | 业务 API |
| `/api/threads/*/uploads` | gateway:8001 | 文件上传（100MB 限制） |
| `/api/sandboxes` | provisioner:8002 | 沙箱管理 |
| `/docs`, `/redoc`, `/openapi.json` | gateway:8001 | API 文档 |
| `/health` | gateway:8001 | 健康检查 |
| `/` (catch-all) | frontend:3000 | 前端页面 |

关键配置：`proxy_buffering off`（SSE 流式支持），超时 600s，运行时 DNS 解析（`set $gateway_upstream`）。

### 6.2 CI/CD 流水线

**配置文件**：[.github/workflows/](file:///workspace/.github/workflows/)

| Workflow | 触发器 | 操作 |
|----------|--------|------|
| `backend-unit-tests.yml` | push/PR (非 draft) | Python 3.12 + uv → `make test` |
| `frontend-unit-tests.yml` | push/PR (非 draft) | Node.js 22 + pnpm → `make test` |
| `e2e-tests.yml` | push/PR (仅 frontend/ 变更) | Playwright Chromium → 结果 artifact 保留 7 天 |
| `lint-check.yml` | push/PR | 后端 Ruff lint + 前端 ESLint + Prettier + TypeScript + Build |
| `container.yaml` | tag `v*` | 构建推送到 GHCR + 构建出处证明 |

#### 容器构建策略

- **backend**: 三阶段构建（builder → dev → runtime）
  - `builder`：安装 build-essential + Node.js 22 + uv，同步依赖
  - `dev`：保留编译工具链，额外安装 Docker CLI
  - `runtime`：精简镜像（去除 build-essential，减小约 200MB）
- **frontend**: 四阶段构建（base → dev → builder → prod）
  - 支持 `NPM_REGISTRY` 构建参数（受限网络环境）
  - 生产镜像仅包含运行时 + 构建产物

---

## 7. 前后端通信协议

### 总体架构

```
[Browser] ──HTTP/SSE──▶ [Next.js (3000)] ──HTTP──▶ [FastAPI Gateway (8001)]
                           │                              │
                     同源代理(/api/*)              LangGraph Runtime
                           │                              │
                      [LangGraph SDK]              [deerflow-harness]
```

### 流式通信

**协议**：SSE（Server-Sent Events）

**端点**：`POST /api/threads/{thread_id}/runs/stream`

**事件类型**：
- `metadata` — 运行元数据（run_id, thread_id）
- `values` — 状态快照（包含完整的消息列表）
- `messages` — 增量消息更新
- `messages/complete` — 消息完成事件
- `updates` — 节点更新
- `custom` — 自定义事件（`task_running`、`llm_retry` 等）
- `end` — 运行结束
- `error` — 运行错误

### REST API

所有业务端点通过自定义 `fetch` 包装器（[fetcher.ts](file:///workspace/frontend/src/core/api/fetcher.ts)）调用：

- 自动注入 `credentials: "include"`（携带 HttpOnly cookie）
- POST/PUT/DELETE/PATCH 自动添加 `X-CSRF-Token` 头
- 401 自动重定向到登录页

### LangGraph SDK

通过 `@langchain/langgraph-sdk` 的 `Client` 类通信（[api-client.ts](file:///workspace/frontend/src/core/api/api-client.ts)）：

```typescript
const client = new LangGraphClient({
  apiUrl: getLangGraphBaseURL(),   // 默认 /api/langgraph（同源代理）
  onRequest: injectCsrfHeader,      // 每次请求注入 CSRF Token
});
```

### 模拟模式

通过 URL 参数 `?mock=true` 启用，模拟路由位于 `app/mock/api/`，提供静态数据，无需后端即可运行。

---

## 8. 认证与授权

### 认证架构

```
[浏览器] ←── HttpOnly Cookie (access_token) ──▶ [Gateway]
   │                                                  │
   │  SSR: getServerSideUser()                         │
   │  → 调用内部网关地址                                  │
   │  → 返回 AuthResult 标签联合体                        │
   │                                                  │
   │  CSR: AuthProvider Context                         │
   │  → 读取 /api/v1/auth/me 获取用户信息                  │
   │  → visibility change 自动刷新                     │
```

### 认证方式

| 方式 | 端点 | 说明 |
|------|------|------|
| 本地邮箱/密码 | `POST /api/v1/auth/login/local` | bcrypt 哈希校验 |
| 注册 | `POST /api/v1/auth/register` | 创建新用户 |
| OAuth | `GET /api/v1/auth/oauth/{provider}` | OAuth 提供商登录 |

### 安全机制

| 机制 | 实现 | 说明 |
|------|------|------|
| JWT | `auth/jwt.py` | `create_access_token()` / `decode_token()`，含过期时间 |
| CSRF | Double Submit Cookie | 状态变更请求需携带 `X-CSRF-Token` 头 |
| 密码 | bcrypt | `hash_password()` / `verify_password()` |
| 权限 | `authz.py` | `@require_permission(resource, action)` 装饰器，支持资源所有权验证 |

### 权限模型

| 资源 | 操作 | 说明 |
|------|------|------|
| `threads` | read/write/delete | 支持 `owner_check=True` 验证所有权 |
| `runs` | create/read/cancel | 运行生命周期管理 |

---

## 9. 项目运行方式

### 前置要求

| 资源 | 要求 |
|------|------|
| CPU | 4 vCPU 或更高 |
| RAM | 8 GB 或更高 |
| Docker | Docker Engine + Docker Compose |
| Node.js | >= 22（本地开发） |
| Python | >= 3.12（本地开发） |

### Docker 部署（推荐）

```bash
# 1. 克隆仓库
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow

# 2. 复制并编辑配置
cp config.example.yaml config.yaml
cp .env.example .env
# 编辑 config.yaml 填入 API Keys
# 编辑 .env 填入环境变量

# 3. 启动生产环境
make up

# 访问 http://localhost:2026
```

### 本地开发

```bash
# 1. 安装依赖
make install

# 2. 启动开发环境
make dev

# 访问 http://localhost:2026
```

### 可用 Make 命令

| 命令 | 说明 |
|------|------|
| `make setup` | 交互式安装向导 |
| `make doctor` | 检查配置和系统要求 |
| `make install` | 安装前后端依赖 + pre-commit hooks |
| `make dev` | 启动开发模式 |
| `make start` | 启动生产模式 |
| `make up` | Docker 生产环境启动 |
| `make down` | Docker 生产环境停止 |
| `make docker-init` | Docker 开发环境初始化 |
| `make docker-start` | Docker 开发环境启动 |
| `make docker-stop` | Docker 开发环境停止 |

### 运行测试

```bash
# 后端测试
cd backend && make test

# 前端单元测试
cd frontend && make test

# 前端 E2E 测试
cd frontend && make test-e2e

# Lint 检查
cd backend && make lint
cd frontend && make lint
```

### 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `PORT` | Nginx 监听端口 | `2026` |
| `NEXT_PUBLIC_BACKEND_BASE_URL` | 前端业务 API 地址 | 同源 |
| `NEXT_PUBLIC_LANGGRAPH_BASE_URL` | LangGraph SDK API 地址 | `/api/langgraph` |
| `DEER_FLOW_INTERNAL_GATEWAY_BASE_URL` | 内部网关地址 | `http://127.0.0.1:8001` |
| `BETTER_AUTH_SECRET` | 前端认证密钥 | 必需配置 |
| `GATEWAY_WORKERS` | Gateway 工作进程数 | `4` |
| `LANGSMITH_TRACING` | LangSmith 追踪 | `false` |

---

## 10. 依赖关系图

### 模块依赖关系

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Docker / Docker Compose                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  nginx   │  │ frontend │  │ gateway  │  │  provisioner     │   │
│  │ (alpine) │  │ (Next.js)│  │ (FastAPI)│  │ (K8s Sandbox)    │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────────────────┘   │
│       │             │             │                                 │
└───────┼─────────────┼─────────────┼─────────────────────────────────┘
        │             │             │
        ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js)                           │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │  App Router (pages)                                            │ │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐ ┌─────────┐ │ │
│  │  │ Landing │ │  Auth    │ │Workspace │ │ Docs │ │  Blog   │ │ │
│  │  └─────────┘ └──────────┘ └────┬─────┘ └──────┘ └─────────┘ │ │
│  └────────────────────────────────┼─────────────────────────────┘ │
│                                   │                                │
│  ┌────────────────────────────────┼─────────────────────────────┐ │
│  │  Components Layer              │                              │ │
│  │  ┌─────────────┐ ┌──────────────┐ ┌──────────┐ ┌─────────┐ │ │
│  │  │ ai-elements │ │  workspace   │ │    ui    │ │ landing │ │ │
│  │  │ (AI交互组件) │ │ (业务组件)    │ │ (基础组件) │ │ (首页)  │ │ │
│  │  └─────────────┘ └──────────────┘ └──────────┘ └─────────┘ │ │
│  └────────────────────────────────┼─────────────────────────────┘ │
│                                   │                                │
│  ┌────────────────────────────────┼─────────────────────────────┐ │
│  │  Core Business Logic           │                              │ │
│  │  ┌──────┐ ┌────────┐ ┌───────┐ ┌───────┐ ┌──────┐ ┌──────┐ │ │
│  │  │threads│ │ agents │ │models │ │skills │ │memory│ │auth  │ │ │
│  │  └──┬───┘ └────────┘ └───────┘ └───────┘ └──────┘ └──┬───┘ │ │
│  │     └──────────────────┬──────────────────────────────┘     │ │
│  └────────────────────────┼────────────────────────────────────┘ │
│                           │                                       │
│  ┌────────────────────────┼────────────────────────────────────┐ │
│  │  API Layer             │                                    │ │
│  │  ┌───────────┐ ┌────────────────┐                          │ │
│  │  │fetcher.ts │ │ api-client.ts  │ (LangGraph SDK)          │ │
│  │  └─────┬─────┘ └───────┬────────┘                          │ │
│  └────────┼───────────────┼──────────────────────────────────-┘ │
└───────────┼───────────────┼──────────────────────────────────────┘
            │               │
            ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Backend (FastAPI)                              │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │  Gateway (app/gateway/)                                        │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │ │
│  │  │Auth MW   │ │CSRF MW   │ │CORS MW   │ │Routers (15个)    │ │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┬─────────┘ │ │
│  └──────────────────────────────────────────────────┼────────────┘ │
│                          │                                          │
│  ┌───────────────────────┼──────────────────────────────────────┐ │
│  │  Services & Deps     │                                       │ │
│  │  ┌──────────┐ ┌──────┴──────┐ ┌──────────┐ ┌─────────────┐ │ │
│  │  │services  │ │  deps       │ │ start_run│ │  SSE 流式    │ │ │
│  │  └──────────┘ └─────────────┘ └──────────┘ └─────────────┘ │ │
│  └───────────────────────┬──────────────────────────────────────┘ │
│                          │                                          │
│  ┌───────────────────────┼──────────────────────────────────────┐ │
│  │  deerflow-harness     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────────┐ │ │
│  │  │  runtime/                                               │ │ │
│  │  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ │ │ │
│  │  │  │RunMgr   │ │ run_agent│ │ StreamBr │ │ RunJournal │ │ │ │
│  │  │  └─────────┘ └──────────┘ └──────────┘ └────────────┘ │ │ │
│  │  └──────────────────────────┬──────────────────────────────┘ │ │
│  │                             │                                 │ │
│  │  ┌──────────────────────────▼──────────────────────────────┐ │ │
│  │  │  agents/                                                 │ │ │
│  │  │  ┌──────────────┐ ┌──────────────────┐ ┌─────────────┐ │ │ │
│  │  │  │make_lead_agt │ │ Middleware (19层) │ │prompt.py    │ │ │ │
│  │  │  └──────┬───────┘ └──────────────────┘ └─────────────┘ │ │ │
│  │  └─────────┼───────────────────────────────────────────────┘ │ │
│  │            │                                                  │ │
│  │  ┌─────────▼───────────────────────────────────────────────┐ │ │
│  │  │  Subsystems                                              │ │ │
│  │  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌─────┐ │ │ │
│  │  │  │Tools │ │SubAgt│ │Skills│ │Sndbox│ │Memory│ │MCP  │ │ │ │
│  │  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └─────┘ │ │ │
│  │  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌────────────────┐│ │ │
│  │  │  │Models│ │Config│ │Guard │ │Trace │ │ Persistence    ││ │ │
│  │  │  └──────┘ └──────┘ └──────┘ └──────┘ └────────────────┘│ │ │
│  │  └─────────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### 关键依赖库

| 库 | 版本 | 用途 |
|----|------|------|
| **Python** | | |
| `langgraph` | >= 1.1.9 | Agent 编排框架 |
| `langchain` | >= 1.2.15 | LLM 抽象层 |
| `langchain-openai` | - | OpenAI 模型适配 |
| `langchain-anthropic` | - | Anthropic Claude 模型适配 |
| `langchain-deepseek` | - | DeepSeek 模型适配 |
| `langchain-mcp-adapters` | - | MCP 协议适配 |
| `fastapi` | >= 0.115.0 | Web 框架 |
| `sqlalchemy` | >= 2.0, < 3.0 | ORM |
| `sse-starlette` | >= 2.1.0 | SSE 支持 |
| `lark-oapi` | >= 1.4.0 | 飞书 SDK |
| `slack-sdk` | >= 3.33.0 | Slack SDK |
| `python-telegram-bot` | >= 21.0 | Telegram SDK |
| `discord.py` | >= 2.7.0（可选） | Discord SDK |
| **TypeScript** | | |
| `next` | ^16.2.6 | React 框架 |
| `react` | ^19.0.0 | UI 框架 |
| `@langchain/langgraph-sdk` | ^1.5.3 | LangGraph SDK 客户端 |
| `@tanstack/react-query` | ^5.90.17 | 服务端状态管理 |
| `nextra` | ^4.6.1 | 文档框架 |
| `@xyflow/react` | ^12.10.0 | 流程图 |
| `tailwindcss` | ^4.0.15 | CSS 框架 |
| `motion` | ^12.26.2 | 动画库 |
| `lucide-react` | ^0.562.0 | 图标库 |
| `zod` | ^3.24.2 | 数据验证 |

---

> 本文档由代码分析自动生成，涵盖了 DeerFlow 2.0 项目的核心架构、模块职责、关键类与函数说明、依赖关系以及运行方式。
> 文档日期：2026-05-18