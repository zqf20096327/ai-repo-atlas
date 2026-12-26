# The-Swarm-Corporation/swarms-rs

⭐ 205 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/The-Swarm-Corporation/swarms-rs) · [官网](https://docs.rs/swarms-rs/latest/swarms_rs/) · 组织维护

**Rust 编写的多智能体编排框架，用于构建与运行 Agent 系统**

以 Rust 编写的多智能体编排框架，提供 LLM 驱动的 Agent（含工具、记忆、规划、重试与持久化）、26 家 provider 的统一 ModelRouter 客户端、#[tool] 宏工具定义以及 MCP（STDIO/SSE）集成。内置 SequentialWorkflow、ConcurrentWorkflow、MixtureOfAgents、Graph Workflow、HierarchicalSwarm、Sub-agents/Handoffs 等多种编排结构，支持批处理执行与状态落盘。面向需要在 Rust 环境中编排多个 LLM Agent 的开发者，需自行配置 provider 的 API key 或本地服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ModelRouter 单一客户端接入 26 家 provider，切换模型仅需改一个字符串
- 支持 Sequential/Concurrent/MoA/Graph/Hierarchical 等多种多 Agent 编排结构
- #[tool] 宏将任意 Rust 函数转为工具，兼容支持 tool calling 的模型
- 支持 MCP 工具（STDIO/SSE）与 Agent 状态持久化

## 适用场景

- 在 Rust 项目中构建带工具与记忆的自主 Agent
- 用层级或图结构编排多个 Agent 协作完成复杂任务
- 通过 OpenRouter 单一 key 并行测试多家 provider 的模型

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14:  The Enterprise-Grade Production-Ready Multi-Agent Orchestration Framework in Rust
> L83: It supports 26 providers:

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/swarms-rs 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-06", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 199 --> 206
    line [200, 201, 202, 203, 204, 205, 205]
```

2026-11-27 200 → 2026-12-26 205（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fe3f1cfb83e6` · [字段定义](../../DATASET.md)*
