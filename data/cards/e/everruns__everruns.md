# everruns/everruns

⭐ 80 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/everruns/everruns) · [官网](https://everruns.com/) · 个人维护

**给开发者的 Rust AI agent 框架与持久化运行时**

Everruns 提供 Rust 语言的 AI agent 框架和持久化运行时：定义 agent、挂接模型与类型化工具、运行多轮会话，并通过统一 API 观察执行。工具 schema 从 Rust 函数推导。三种运行方式：框架嵌入自身二进制、agentd 独立守护进程、自托管平台（含 PostgreSQL、Web UI、Docker Compose、Kubernetes 部署）。平台支持将 agent 发布到 Slack、web chat、A2A、webhooks、语音、MCP，并含组织权限、观测、预算与评估功能。项目为个人维护的非商业 pre-1.0 项目，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 框架：类型化工具 schema 自动从函数推导，多轮会话由 Engine 管理
- 三种运行形态：嵌入框架 / agentd 守护进程 / 自托管平台
- 平台支持发布到 Slack、web chat、A2A、webhooks、语音、MCP 等渠道
- 自带威胁模型与安全测试文档，覆盖租户隔离与沙箱

## 适用场景

- 在 Rust 应用中嵌入多轮对话 agent 并挂接自定义工具
- 自托管持久化 agent 平台并发布到 Slack/网页等渠道
- 为 agent 配置预算、观测与评估

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Everruns is an open-source framework and durable runtime for AI agents in Rust.
> L71: |Framework|`agentd`|Self-hosted platform|
> L103: The self-hosted Platform adds durable execution, a data plane that

## 星数曲线

```mermaid
xychart-beta
    title "everruns/everruns 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 70 --> 81
    line [71, 72, 73, 74, 75, 76, 77, 79, 80, 80]
```

2026-11-25 71 → 2026-12-24 80（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bb09dc408025` · [字段定义](../../DATASET.md)*
