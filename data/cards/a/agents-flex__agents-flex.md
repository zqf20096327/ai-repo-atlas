# agents-flex/agents-flex

⭐ 1,064 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护

**Java 开发者的轻量 LLM 应用/Agent 开发框架**

面向 Java 生态的 LLM 应用开发框架，将 ChatModel、Embedding、图像/音频、RAG、向量库、Tool Calling、MCP、Skills、Text2SQL、子 Agent、Web 搜索等能力组织为独立 Maven 模块，开发者按需组合而不绑定特定运行时或应用框架。提供持久化 Agent 运行时（快照恢复、审批、中间件、事件流）、OpenTelemetry 可观测性、重试/熔断/负载均衡等生产化机制。要求 JDK 8+（MCP 模块 JDK 17+），通过 Maven BOM 或 Spring Boot starter 引入。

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

- 统一模型抽象：ChatModel/EmbeddingModel/ImageModel/RerankModel 等接口封装多家供应商
- 持久化 Agent 运行时：快照恢复、工具审批、中间件与事件流
- 完整 RAG 构件：解析、切分、Embedding、多种向量库与 Rerank
- MCP 客户端支持 stdio/http-sse/http-stream 传输并转换为 Tool

## 适用场景

- 构建智能客服与企业知识库
- 自然语言数据分析（Text2SQL）
- 同时接入多家模型供应商的 Java 服务
- 搭建带工具编排与 Skills 的 Agent 工作流

## 场景标签

`Agent 框架` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1055 --> 1066
    line [1057, 1056, 1057, 1059, 1060, 1061, 1062, 1063, 1065, 1065]
```

2026-11-18 1,057 → 2026-12-17 1,065（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2a619dca1126` · [字段定义](../../DATASET.md)*
