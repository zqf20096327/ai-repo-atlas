# everruns/everruns

⭐ 75 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/everruns/everruns) · [官网](https://everruns.com/) · 个人维护

**Rust AI agent 框架与持久化运行时，可自托管运行**

Everruns 提供 Rust 的 agent 框架与持久化运行时：定义 agent、挂接模型与类型化工具、运行多轮会话，并通过面向应用的 API 观察执行。框架可作为 crate 嵌入 Rust 应用，也可运行独立守护进程 agentd 或自托管完整平台（含 PostgreSQL、Web UI、渠道发布、持久化执行、观测与预算）。项目为个人维护的非商业社区项目，pre-1.0，处于活跃开发阶段。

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

- 从 Rust 函数推导工具 schema，模型可在回合中调用工具
- 三种运行形态：嵌入框架、agentd 守护进程、自托管平台（Docker/Kubernetes）
- 平台可将 agent 发布到 Slack、web chat、A2A、webhooks、定时任务、语音、HTTP 与 MCP
- 提供 Rust、Python、TypeScript SDK 与 OpenAPI 3.0 API 参考

## 适用场景

- 在 Rust 应用中嵌入多轮 agent 会话与类型化工具
- 在自己的服务器或 Kubernetes 上自托管 agent 平台
- 把 agent 发布到 Slack、网页聊天、webhook 等多个渠道
- 为编码 agent 安装 Everruns 技能以代为构建和调试 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Everruns is an open-source framework and durable runtime for AI agents in Rust.
> L53: The `everruns` crate keeps the application-facing agent
> L71: |Framework|`agentd`|Self-hosted platform|

## 星数曲线

```mermaid
xychart-beta
    title "everruns/everruns 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 66 --> 76
    line [67, 68, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-15 67 → 2026-12-14 75（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e026b158aac8` · [字段定义](../../DATASET.md)*
