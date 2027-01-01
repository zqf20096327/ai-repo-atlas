# llm4s/llm4s

⭐ 302 · Scala · MIT · 推送 2026-12-31 · [GitHub](https://github.com/llm4s/llm4s) · [官网](https://llm4s.org) · 组织维护

**Scala/JVM 开发者构建 LLM 应用的统一工具包**

面向 Scala 3/JVM 的 LLM 应用框架：以单一客户端 API 接入多个聊天服务商，提供 agent 与工具调用、RAG 与向量存储、memory、guardrails、tracing/metrics、工作区隔离及 MCP 支持。自 0.5.0 起按模块拆分发布，核心不含服务商客户端，各服务商经 SPI 以独立模块注册；七个模块承诺 1.x 源码与二进制兼容并由 MiMa 检查，其余模块为 Beta/Experimental。发布于 Maven Central，要求 Scala 3.7.x 与 JDK 21。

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

- 一个 API 接入 18 个聊天服务商，含本地 Ollama 与 JVM 内运行的 Jlama
- agent 框架支持单/多 agent 工作流与工具调用
- RAG、嵌入、检索工作流与 RAGAS 评测内置
- 模块化发布：服务商客户端经 SPI 独立注册，核心无服务商依赖

## 适用场景

- 在 Scala/JVM 企业系统中接入多家 LLM 服务商
- 构建带工具调用与多 agent 的 LLM 应用
- 搭建带评测与可观测性的 RAG 工作流

## 场景标签

`Agent 框架` `多智能体` `RAG` `LLM 可观测性` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `77501ab38c44` · [字段定义](../../DATASET.md)*
