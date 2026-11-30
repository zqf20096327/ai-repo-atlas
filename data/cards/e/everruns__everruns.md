# everruns/everruns

⭐ 72 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/everruns/everruns) · [官网](https://everruns.com/) · 个人维护

**给 Rust 开发者的 AI agent 框架与持久化运行时**

用 Rust 构建 AI agent 的开源框架与持久化运行时：定义 agent、挂载模型与带类型的工具，运行多轮会话，通过面向应用的 API 观察执行。提供两种形态——嵌入 Rust 应用的框架 crate，以及自托管的 Platform（控制面、worker 池、Web UI、远程 API、持久化执行），可发布到 Slack、web chat、A2A、webhooks、MCP 等通道，支持观测、预算与评测。个人非商业项目，pre-1.0，MIT 许可，README 提示处于活跃开发、接口可能快速变化。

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

- 框架 crate 从 Rust 函数推导工具 schema，模型可在回合中调用
- 自托管 Platform 提供持久化执行、worker 池、Web UI 与远程 API
- 支持文件系统、shell、web、Lua 与 MCP 工具边界
- 提供 Rust/Python/TypeScript SDK、OpenAPI 3.0 与 llms.txt 文档索引

## 适用场景

- 在 Rust 应用中嵌入多轮 agent 会话与类型化工具调用
- 自托管一个带权限管理和预算控制的 agent 运行平台
- 把 agent 发布到 Slack、webhooks、定时任务等通道

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Everruns is an open-source framework and durable runtime for AI agents in Rust.
> L53: The `everruns` crate keeps the application-facing agent
> L71: |Framework|Self-hosted platform|

## 星数曲线

```mermaid
xychart-beta
    title "everruns/everruns 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-28", "2026-11-30"]
    y-axis "stars" 60 --> 73
    line [61, 62, 61, 66, 67, 68, 70, 71, 72, 72]
```

2026-10-28 61 → 2026-11-30 72（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `26d5427e6e2b` · [字段定义](../../DATASET.md)*
