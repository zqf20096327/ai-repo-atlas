# henomis/phero

⭐ 79 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/henomis/phero) · [官网](http://simonevellei.com/phero/) · 个人维护

**Go 多智能体系统构建框架，供开发者编排 agent**

Phero 是一个用 Go 编写的多智能体 AI 系统构建框架。它提供 agent 编排（运行时 handoff、A2A/NATS/ACP 协议）、provider 无关的 LLM 抽象层（OpenAI 兼容端点、Anthropic、Google Gemini）、内置 RAG 管线（embeddings、Qdrant/pgvector/Weaviate 向量存储、文本分块）、SKILL.md 技能系统、MCP 工具集成、文件/Bash 工具及基于 span 的 tracing（含 OpenTelemetry 导出与 token 用量/成本统计）。面向使用 Go 构建智能体应用的开发者，需 Go 1.26.4 及以上和一个 LLM provider，以库形式使用，examples/ 目录含 30 余个示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 编排：角色分工、运行时 handoff、fan-out
- LLM 抽象层支持 OpenAI 兼容端点、Anthropic 与 Google Gemini，带中间件（重试/限流/缓存）
- 内置 RAG 管线与 Qdrant、PostgreSQL/pgvector、Weaviate 向量存储
- A2A/NATS/ACP 协议支持，agent 可作为 HTTP 服务或 NATS 微服务暴露

## 适用场景

- 用 Go 构建多 agent 协作工作流（如 orchestrator-workers、辩论委员会）
- 搭建带语义记忆或本地文档检索（RAG）的聊天机器人
- 将 agent 暴露为 A2A HTTP 服务或接入 Zed 等编辑器

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Phero is a modern Go framework for building multi-agent AI systems. Like ants in a colony, agents in Phero cooperate
> L13: - **🤝 Agent orchestration** Multi-agent workflows with role specialization, coordination, and agent handoffs
> L28: - **🧩 LLM abstraction** Work with OpenAI-compatible endpoints (OpenAI, Ollama, etc.), Anthropic and Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "henomis/phero 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-02"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-12-04 78 → 2027-01-02 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ab412c985fa1` · [字段定义](../../DATASET.md)*
