# llm4s/llm4s

⭐ 302 · Scala · MIT · 推送 2026-12-31 · [GitHub](https://github.com/llm4s/llm4s) · [官网](https://llm4s.org) · 组织维护

**面向 JVM/Scala 开发者的 LLM 应用工具包**

LLM4S 是构建于 Scala 3 与 JVM 之上的 LLM 应用框架，发布于 Maven Central（当前 1.1.0，需 JDK 21）。单一 API 覆盖 18 个聊天 provider，提供 agent 与工具调用、RAG 与向量存储、内存、护栏、追踪与指标、工作区隔离、MCP 支持及图像/语音 API。自 0.5.0 起按模块拆分：七个核心模块跨 1.x 保持源码与二进制兼容（MiMa 检查），provider 客户端经 SPI 注册，Langfuse/Prometheus 可观测性在独立模块中。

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

- 18 个聊天 provider 统一在一个 API 之后，含 Ollama 本地运行与任意 OpenAI 兼容端点
- 七个冻结模块跨 1.x 源码与二进制兼容，由 MiMa 在每个 PR 检查
- 内置 agent 框架、RAG/RAGAS 评测、MCP 与 Langfuse/Prometheus 可观测性模块
- 提供 doctor CLI 一键检查 JDK、provider 配置与 API key

## 适用场景

- 在 Scala/JVM 企业系统中接入多家 LLM provider
- 构建带工具调用与 MCP 的单/多 agent 工作流
- 搭建带护栏、追踪与成本统计的生产级 LLM 应用
- 用 cookbook 示例在无 API key 下学习框架用法

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L53: LLM4S provides a simple, robust, and scalable framework for building LLM applications in Scala. While most LLM work
> L61: The framework already provides multi-provider clients, agents and tool calling, RAG and vector stores, memory, guar
> L82: - **Multi-Provider Support**: Eighteen chat providers behind one API: OpenAI, Azure OpenAI, Requesty, Anthropic, Go

## 星数曲线

```mermaid
xychart-beta
    title "llm4s/llm4s 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 279 --> 304
    line [281, 282, 284, 285, 287, 289, 290, 291, 292, 293, 295, 294, 296, 297, 299, 300, 301, 302, 302]
```

2026-12-03 281 → 2027-01-01 302（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `67551e07464e` · [字段定义](../../DATASET.md)*
