# agents-flex/agents-flex

⭐ 1,065 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护 · 中文 README

**Java 生态的轻量级 AI 应用开发框架，用于组装 LLM 调用、Agent 与 RAG**

面向 Java 开发者的模块化 AI 应用开发框架，将 ChatModel、Embedding、图像、音频、MCP、Skills、Text2SQL、向量存储、Web 搜索等能力拆分为约 30 个 Maven 模块，按需引入。核心抽象兼容 Java 8+，提供同步与流式一致的 API、注解式 Tool Calling、带快照恢复与审批的持久化 Agent 运行时，以及模型路由、重载均衡、熔断和 OpenTelemetry 可观测性等生产特性。MCP 模块要求 JDK 17+。适用对象为需要同时接入多家模型服务并构建智能客服、知识库、数据分析等 Java 服务的开发者。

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

- 统一模型抽象（ChatModel/EmbeddingModel/ImageModel/RerankModel 等）与同步/流式一致 API
- 持久化 Agent 运行时：快照恢复、工具审批、中间件与事件流
- 完整 RAG 组件链：解析、切分、Embedding、向量库、检索与 Rerank
- MCP、文件系统 Skills、Sub-agent、LLM Wiki 与 Text2SQL 安全拦截器模块

## 适用场景

- 构建智能客服与企业知识库
- 自然语言数据分析（Text2SQL）
- 在 Java 服务中接入多家模型提供商并做路由与负载均衡
- 为 Agent 加载 MCP 工具与本地 Skills 包

## 场景标签

`Agent 框架` `RAG` `模型网关` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1056 --> 1066
    line [1057, 1059, 1060, 1061, 1062, 1063, 1065, 1064, 1065, 1065]
```

2026-11-22 1,057 → 2026-12-21 1,065（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81776912f922` · [字段定义](../../DATASET.md)*
