# agents-flex/agents-flex

⭐ 1,074 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护

**Java 开发者的轻量 AI Agent 应用开发框架**

面向 Java 生态的 AI 应用开发框架，将 LLM 调用、Tool Calling、Agent、RAG、向量存储、Embedding、图像生成、音频、MCP、Skills、Text2SQL 等能力组织为独立 Maven 模块，按需组合。核心兼容 Java 8+，MCP 模块要求 JDK 17+；提供统一模型抽象接口、同步与流式 API、快照恢复与工具审批的持久化 Agent 运行时、OpenTelemetry 可观测性及重试/熔断/负载均衡等生产化机制。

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

- 统一 ChatModel/EmbeddingModel/ImageModel/RerankModel 抽象，覆盖多模型服务商
- 持久化 Agent 运行时：快照恢复、工具审批、中间件、事件流
- 完整 RAG 组件链：文档解析、切分、Embedding、向量库、检索与 Rerank
- MCP 客户端支持 stdio/http-sse/http-stream 传输并转换外部工具

## 适用场景

- 构建智能客服与企业知识库
- 自然语言数据分析（Text2SQL）
- 接入多家模型服务商的 Java 服务
- 搭建基于插件的工具型 Agent 系统

## 场景标签

`Agent 框架` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis
> L32: |`agents-flex-chat`|Chat model integrations: OpenAI-compatible APIs, Qwen, Ollama, DeepSeek, LiteLLM, llmman|

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1059 --> 1075
    line [1060, 1061, 1062, 1063, 1065, 1064, 1065, 1066, 1069, 1070, 1072, 1074]
```

2026-12-02 1,060 → 2026-12-31 1,074（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f78b9f0a64b2` · [字段定义](../../DATASET.md)*
