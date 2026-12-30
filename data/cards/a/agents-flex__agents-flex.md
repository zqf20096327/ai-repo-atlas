# agents-flex/agents-flex

⭐ 1,072 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护 · 中文 README

**为 Java 开发者提供构建 LLM 应用与 Agent 的框架**

面向 Java 生态的 AI 应用开发框架，将 LLM 调用、Tool Calling、Agent、RAG、向量存储、Embedding、图像/音视频生成、MCP、Skills、Text2SQL 等组织为可独立组合的模块。提供统一模型抽象接口、同步/流式一致 API、持久化 Agent 运行时（快照恢复、工具审批）、拦截器链、OpenTelemetry 可观测性。多数模块要求 JDK 8+，MCP 模块需 JDK 17+，通过 Maven 依赖引入，可作为依赖接入 Spring Boot 或纯 Java 工程。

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

- 模块化组织 LLM 调用、RAG、Agent、MCP、Text2SQL 等能力
- 统一 ChatModel/EmbeddingModel/ImageModel/RerankModel 抽象接口
- 持久化 Agent 运行时：快照恢复、工具审批、中间件、事件流
- 生产化设计：模型路由、重试、负载均衡、熔断、OpenTelemetry

## 适用场景

- 在 Java/Spring Boot 服务中接入多家模型提供方
- 构建企业知识库与 RAG 问答系统
- 开发智能客服与自然语言数据分析应用
- 编排带工具审批与子 Agent 的工作流

## 场景标签

`Agent 框架` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis
> L16: - **Complete Tool Calling flow**: Supports annotation-based scanning, programmatic tool building, tool execution, t

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30"]
    y-axis "stars" 1059 --> 1073
    line [1060, 1061, 1062, 1063, 1065, 1064, 1065, 1066, 1069, 1070, 1072]
```

2026-12-01 1,060 → 2026-12-30 1,072（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6c2e0bbd4d78` · [字段定义](../../DATASET.md)*
