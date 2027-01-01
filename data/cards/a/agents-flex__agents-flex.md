# agents-flex/agents-flex

⭐ 1,074 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护

**Java 生态的轻量级 AI 应用开发框架，整合 LLM/RAG/Agent 模块**

面向 Java 开发者的 AI 应用开发框架，将 LLM 调用、Tool Calling、Agent 运行时、RAG、向量存储、Embedding、图像/音频生成、MCP、Skills、Text2SQL 等能力组织为可按需组合的 Maven 模块。提供统一模型抽象与同步/流式 API、快照恢复与工具审批的持久化 Agent 运行时、含重试/负载均衡/熔断与 OpenTelemetry 观测的生产化设计。多数模块要求 JDK 8+，MCP 模块要求 JDK 17+，通过 Maven 依赖引入，支持纯 Java 或 Spring Boot。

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

- 约 40 个 Maven 模块按需组合，兼容 Java 8+ 与 Spring Boot
- 持久化 Agent 运行时：快照恢复、工具审批、中间件与事件流
- 完整 RAG 组件链：解析、分割、Embedding、向量库、Rerank
- MCP/Skills 支持：stdio/http-sse/http-stream 传输与文件系统技能加载

## 适用场景

- 构建智能客服与企业知识库
- 自然语言数据分析与 Text2SQL
- 同时接入多家模型提供商的 Java 服务
- 基于 MCP 与 Skills 的插件化工具系统

## 场景标签

`Agent 框架` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis
> L14: - **Unified model abstractions**: `ChatModel`, `EmbeddingModel`, `ImageModel`, `RerankModel`, and other interfaces 

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1060 --> 1075
    line [1061, 1062, 1063, 1065, 1064, 1065, 1066, 1069, 1070, 1072, 1074, 1074]
```

2026-12-03 1,061 → 2027-01-01 1,074（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `58e815fdb545` · [字段定义](../../DATASET.md)*
