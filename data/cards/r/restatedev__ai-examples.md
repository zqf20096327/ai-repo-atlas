# restatedev/ai-examples

⭐ 100 · Python · 推送 2026-11-27 · [GitHub](https://github.com/restatedev/ai-examples) · [官网](https://ai.restate.dev) · 组织维护

**用 Restate 构建持久化 AI Agent 与工作流的示例集**

Restate 官方维护的可运行示例仓库，展示如何用持久执行、状态与会话编排构建 AI Agent：涵盖持久 Agent、多 Agent 编排、人工审批暂停/恢复、并行工具调用、竞争竞速、错误重试与 Saga 回滚等模式，并为每种模式提供 agentlib、TS/Python DIY 及 Vercel AI、OpenAI Agents、Google ADK、Pydantic AI、LangChain 等 SDK 的模板。另含 MCP/A2A 协议示例、可观测性集成（Langfuse/Phoenix 等）与编码 Agent、Deep Research 等端到端进阶示例，支持 6 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久执行：失败重试与恢复，不重复已完成步骤
- 多种 Agent 编排模式（orchestrator-worker、竞速、中断重生成等）附各 SDK 模板
- 人工审批、暂停/恢复、回滚与执行日志检查
- MCP 与 A2A 协议集成示例及可观测性集成

## 适用场景

- 构建可崩溃恢复、长时间运行的 AI Agent
- 为多 Agent 系统引入人工审批与审计
- 用 Restate 编排 MCP 工具调用或 A2A 任务
- 为已有 Agent SDK 找持久化部署参考架构

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: This repo contains a set of runnable examples of AI agents and workflows, using **Durable Execution, state, and orch
> L12: Restate is a durable runtime for agents and backends. It gives you:
> L29: 3. **An agent SDK integration**: Use Restate with frameworks such as Vercel AI, OpenAI Agents, Google ADK, Pydantic

## 星数曲线

```mermaid
xychart-beta
    title "restatedev/ai-examples 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-25", "2026-11-28"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 93, 97, 98, 99, 100, 100]
```

2026-10-26 93 → 2026-11-28 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a659923a594b` · [字段定义](../../DATASET.md)*
