# achetronic/adk-utils-go

⭐ 137 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/achetronic/adk-utils-go) · 组织维护

**为 Go 开发者提供 Google ADK 的 LLM 客户端与会话/记忆工具库**

面向 Google Agent Development Kit（ADK）的 Go 工具与实现集合：提供兼容 ADK 的 OpenAI Chat Completions、OpenAI Responses 与 Anthropic 三类 LLM 客户端，支持流式输出、工具调用、图像输入与扩展思考；另含 Redis 会话持久化、PostgreSQL+pgvector 语义记忆及配套记忆工具集、文件系统工件存储（带版本）、基于 LLM 摘要的上下文窗口管理，以及将每次 LLM 调用以 OTLP/HTTP 追踪到 Langfuse 的可观测性插件。通过 go get 安装，以 Go 库形式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 ADK 的 OpenAI 与 Anthropic LLM 客户端，含流式、工具调用、图像输入与扩展思考
- Provider dialect 机制适配偏离 OpenAI wire 形状的推理后端（Kimi、vLLM、llama.cpp 等）
- Redis 会话持久化与 PostgreSQL+pgvector 语义记忆及 agent 可调用的记忆工具集
- Langfuse 插件经 OTLP/HTTP 追踪每次 LLM 调用，支持多种 ADK agent 拓扑

## 适用场景

- 用 Go 构建 ADK agent 并接入 OpenAI/Anthropic 或兼容网关
- 为 agent 提供跨会话的会话持久化与长期语义记忆
- 对 agent 的 LLM 调用做 Langfuse 全链路追踪与成本统计
- 为 agent 提供带版本管理的文件工件存取

## 场景标签

`LLM 可观测性` `Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Utilities and implementations for Google's Agent Development Kit (ADK) in Go.
> L9: - **LLM Clients**: OpenAI (Chat Completions), OpenAI Responses, and Anthropic clients compatible with ADK
> L14: - **Context Guard**: Automatic context window management with LLM-powered summarization

## 星数曲线

```mermaid
xychart-beta
    title "achetronic/adk-utils-go 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 132 --> 138
    line [133, 134, 135, 136, 137, 137]
```

2026-11-24 133 → 2026-12-23 137（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `def45f9d61ea` · [字段定义](../../DATASET.md)*
