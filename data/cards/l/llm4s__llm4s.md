# llm4s/llm4s

⭐ 301 · Scala · MIT · 推送 2026-12-25 · [GitHub](https://github.com/llm4s/llm4s) · [官网](https://llm4s.org) · 组织维护

**Scala/JVM 开发者构建 LLM 应用的统一工具包**

LLM4S 是面向 Scala 3 与 JVM 的 LLM 应用开发框架，通过单一 API 接入 18 家聊天服务商，提供 agent 与工具调用、RAG 与向量存储、memory、guardrails、追踪与指标、MCP 支持及图像语音 API。0.5.0 起按模块拆分（core/agent/observability/各 provider 客户端），七个冻结模块在 1.x 内保持源码与二进制兼容并由 MiMa 校验；发布于 Maven Central，要求 Scala 3.7.x 与 JDK 21。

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

- 18 家聊天服务商统一 API，含 Ollama 本地模型与 JVM 内运行的 Jlama
- agent 框架、工具调用、RAG、RAGAS 评测、MCP 支持
- 七个冻结模块 1.x 源码/二进制兼容，MiMa 逐 PR 校验
- Langfuse 追踪与 Prometheus 指标模块化集成

## 适用场景

- 用 Scala/JVM 技术栈构建 LLM 应用而不切换到 Python
- 同一套代码在多家云端与本地 Ollama 间切换或回退
- 构建单/多 agent 工作流与工具调用管线
- 需要追踪、指标与成本控制的 LLM 服务工程化

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L53: LLM4S provides a simple, robust, and scalable framework for building LLM applications in Scala. While most LLM work
> L82: - **Multi-Provider Support**: Eighteen chat providers behind one API: OpenAI, Azure OpenAI, Requesty, Anthropic, Go

## 星数曲线

```mermaid
xychart-beta
    title "llm4s/llm4s 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 277 --> 303
    line [280, 279, 280, 281, 282, 284, 285, 287, 289, 290, 291, 292, 293, 295, 294, 296, 297, 299, 300, 301, 301]
```

2026-11-27 280 → 2026-12-26 301（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c4d83c86dd73` · [字段定义](../../DATASET.md)*
