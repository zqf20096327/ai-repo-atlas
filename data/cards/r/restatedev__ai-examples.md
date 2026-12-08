# restatedev/ai-examples

⭐ 103 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/restatedev/ai-examples) · [官网](https://ai.restate.dev) · 组织维护

**基于 Restate 的 AI agent 与工作流可运行示例集**

Restate 官方维护的示例集合，展示如何用 Restate 的持久执行、状态与会话协调机制构建 AI agent 与工作流。提供三种构建路径：Restate Harness（TypeScript agent harness）、直接基于 Restate 自建、以及与 Vercel AI SDK、OpenAI Agents SDK、Google ADK、Pydantic AI、LangChain 等框架的集成模板。示例覆盖持久 agent、人工审批暂停/恢复、多 agent 编排、并行工具调用、错误重试、回滚、流式响应等模式，并包含 MCP/A2A 协议示例与可观测性集成。示例支持 TypeScript、Python、Java、Kotlin、Go、Rust 六种语言。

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

- 提供 Restate Harness、DIY、Agent SDK 集成三种构建路径
- 覆盖编排模式（并行工具调用、orchestrator-worker、evaluator-optimizer 等）与可靠性模式（重试、Saga 回滚）
- 包含 MCP 工具暴露与 Google A2A 协议实现示例
- 附 Restate 文档 MCP 服务器与 Claude Code/Codex 插件配置

## 适用场景

- 学习如何让 agent 在崩溃后自动恢复并继续执行
- 为多 agent 编排搭建带审批、超时与回滚的运行时
- 参考模板将 Restate 接入现有 agent 框架

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: This repo contains a set of runnable examples of AI agents and workflows, using **Durable Execution, state, and orch
> L29: 3. **An agent SDK integration**: Use Restate with frameworks such as Vercel AI, OpenAI Agents, Google ADK, Pydantic
> L39: Restate integrates with popular Agent SDKs and with all LLM SDKs (only abstracting away the LLM API).

## 星数曲线

```mermaid
xychart-beta
    title "restatedev/ai-examples 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 96 --> 104
    line [97, 98, 99, 100, 101, 102, 103, 103]
```

2026-11-08 97 → 2026-12-08 103（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6e4201560f1f` · [字段定义](../../DATASET.md)*
