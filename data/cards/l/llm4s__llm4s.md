# llm4s/llm4s

⭐ 302 · Scala · MIT · 推送 2026-12-29 · [GitHub](https://github.com/llm4s/llm4s) · [官网](https://llm4s.org) · 组织维护

**面向 Scala/JVM 开发者的 LLM 应用工具包：统一客户端接多模型**

为 Scala 3/JVM 平台构建 LLM 应用提供框架：一个统一客户端接入 18 个聊天 provider，并提供 agent 框架、工具调用、RAG 与向量存储、memory、guardrails、tracing/metrics、MCP 支持及图像与语音 API。自 0.5 起按模块拆分发布（core/agent/openai/anthropic/gemini/ollama/observability 等），provider 通过 SPI 注册，七个冻结模块遵循语义化版本并由 MiMa 检查兼容性。当前发布 v1.1.0，要求 Scala 3.7.x 与 JDK 21，发布于 Maven Central。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个聊天 provider 共用一个 API（OpenAI、Anthropic、Gemini、Ollama、Azure 等）
- agent 框架、工具调用、RAG、memory、guardrails、MCP 一体化模块
- 七个冻结模块跨 1.x 源码与二进制兼容（MiMa 校验）
- Langfuse/Prometheus 可观测性模块与 provider 原始交换日志

## 适用场景

- 在 Scala/JVM 企业系统中接入多家 LLM provider
- 构建带工具调用的单/多 agent 工作流
- 搭建含向量检索与 RAGAS 评估的 RAG 应用
- 为 LLM 应用接入 tracing、metrics 与成本追踪

## 场景标签

`Agent 框架` `多智能体` `RAG` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L53: LLM4S provides a simple, robust, and scalable framework for building LLM applications in Scala. While most LLM work
> L61: The framework already provides multi-provider clients, agents and tool calling, RAG and vector stores, memory, guar
> L82: - **Multi-Provider Support**: Eighteen chat providers behind one API: OpenAI, Azure OpenAI, Requesty, Anthropic, Go

## 星数曲线

```mermaid
xychart-beta
    title "llm4s/llm4s 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 278 --> 304
    line [280, 281, 282, 284, 285, 287, 289, 290, 291, 292, 293, 295, 294, 296, 297, 299, 300, 301, 302, 302]
```

2026-12-01 280 → 2026-12-30 302（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `25678d29cc2a` · [字段定义](../../DATASET.md)*
