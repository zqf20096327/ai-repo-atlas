# ortus-boxlang/bx-ai

⭐ 21 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ortus-boxlang/bx-ai) · [官网](https://www.boxlang.io) · 组织维护

**BoxLang 官方 AI 模块：统一 API 构建多模型 Agent 与 RAG**

BoxLang 语言的官方 AI 库模块，以统一流式 API 编排 16+ 个 AI 提供商的多模型工作流、自主 Agent、RAG 管道与 AI 应用。提供命名 Profile 机制按调用切换模型、多租户记忆（20+ 记忆类型）、12 个向量数据库接入、30+ 文件格式加载器、函数调用工具、流式输出、结构化输出、中间件与 35+ 生命周期事件。运行于 JVM 的 BoxLang 环境，可部署到 OS 应用、AWS Lambda 与 Web 应用。Apache 2 开源，另有付费企业支持版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API 统一 16+ 个 AI 提供商，配置切换即可更换模型
- 自主 Agent 支持记忆、工具、子代理与多步推理；含 MCP 协议构建与消费
- 多租户记忆隔离与 12 个向量数据库（ChromaDB/Pinecone 等）的 RAG 支持
- 运行时能力发现 API，调用不支持操作时抛出明确异常

## 适用场景

- 在 BoxLang/JVM 项目中接入多家大模型而无需改代码
- 构建带记忆和工具调用的自主 Agent 应用
- 用 Ollama 或 Docker Model Runner 在本地离线运行模型
- 在 AWS Lambda 上部署无服务器 AI 应用

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: Welcome to the **BoxLang AI Module** 🚀 The official AI library for BoxLang that provides a unified, fluent API to o
> L32: - 🔌 **16+ AI Providers** - Single API for OpenAI, Claude, AWS Bedrock, Gemini, Grok, MiniMax, Ollama, DeepSeek, and
> L34: - 🤖 **AI Agents** - Autonomous agents with memory, tools, sub-agents, and multi-step reasoning

## 星数曲线

```mermaid
xychart-beta
    title "ortus-boxlang/bx-ai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `24cd720f7808` · [字段定义](../../DATASET.md)*
