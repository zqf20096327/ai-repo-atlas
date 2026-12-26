# ortus-boxlang/bx-ai

⭐ 21 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ortus-boxlang/bx-ai) · [官网](https://www.boxlang.io) · 组织维护

**BoxLang 官方 AI 模块：统一 API 编排多模型 Agent 与 RAG**

Ortus Solutions 维护的 BoxLang 官方 AI 模块，运行于 JVM 的 BoxLang 环境。提供统一流式 API，通过同一套接口调用 16+ 家 AI 提供商，配置切换即可更换模型；内置自主 Agent（记忆/工具/子 Agent）、向量记忆与 RAG（12 种向量库）、30+ 格式文档加载、AI Pipeline 编排、MCP 服务构建与消费、Skills 自动加载、流式输出与结构化输出。部署形态覆盖 OS 脚本、Web 应用与 AWS Lambda；安装依赖 BoxLang 模块安装器或 CommandBox。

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

- 16+ 提供商统一 API，配置级切换（Profiles 命名组合）
- Agent 支持记忆、工具调用、子 Agent 与多步推理
- 12 种向量数据库与 30+ 格式文档加载器支持 RAG
- 运行时能力发现 API，调用不支持的操作抛出明确异常

## 适用场景

- 在 BoxLang/JVM 项目中接入多家 LLM 而不绑定单一供应商
- 构建带工具调用与多租户记忆的自主 Agent
- 用 PDF/Word/网页等文档搭建 RAG 问答管线
- 在 AWS Lambda 上部署 serverless AI 应用

## 场景标签

`RAG` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: Welcome to the **BoxLang AI Module** 🚀 The official AI library for BoxLang that provides a unified, fluent API to o
> L32: - 🔌 **16+ AI Providers** - Single API for OpenAI, Claude, AWS Bedrock, Gemini, Grok, MiniMax, Ollama, DeepSeek, and

## 星数曲线

```mermaid
xychart-beta
    title "ortus-boxlang/bx-ai 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `09506899481a` · [字段定义](../../DATASET.md)*
