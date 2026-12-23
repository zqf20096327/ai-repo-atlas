# everruns/everruns

⭐ 80 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/everruns/everruns) · [官网](https://everruns.com/) · 个人维护

**给 Rust 开发者的 AI agent 框架与持久化运行时**

用 Rust 构建 AI agent 的开源框架与持久化运行时：定义 agent、挂接模型与类型化工具、运行多轮会话，通过面向应用的 API 观察执行。提供三种运行方式——嵌入自身 Rust 二进制的框架、独立 agentd 守护进程、自托管完整平台（PostgreSQL、Web UI、分布式分片）。支持从工具函数自动派生 schema、MCP/filesystem/shell 等能力边界、事件流与取消、持久化状态；自带威胁模型与安全测试文档。pre-1.0，变动较快。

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

- 从 Rust 函数自动派生工具 schema，供模型在回合中调用
- 三种运行形态：嵌入式框架 / agentd 守护进程 / 自托管平台（Docker Compose、Kubernetes）
- 平台将 agent 发布到 Slack、web chat、A2A、webhooks、voice、MCP 等通道
- 内置稳定 ID 跟踪的威胁模型与安全测试文档

## 适用场景

- 在 Rust 应用中嵌入多轮 agent 会话与类型化工具调用
- 自托管多租户 agent 平台，统一管理组织、权限与预算
- 在 Kubernetes 上运行可分片扩展的持久化 agent 执行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Everruns is an open-source framework and durable runtime for AI agents in Rust.
> L53: The `everruns` crate keeps the application-facing agent
> L103: The self-hosted Platform adds durable execution, a data plane that

## 星数曲线

```mermaid
xychart-beta
    title "everruns/everruns 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 70 --> 81
    line [71, 72, 73, 74, 75, 76, 77, 79, 80, 80]
```

2026-11-24 71 → 2026-12-23 80（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d5acebaea9be` · [字段定义](../../DATASET.md)*
