# agents-flex/agents-flex

⭐ 1,069 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护 · 中文 README

**Java 生态的轻量 AI 应用开发框架，整合 LLM/RAG/Agent 模块**

面向 Java 开发者的 AI 应用开发框架，将 LLM 调用、Tool Calling、Agent 运行时、RAG、向量存储、Embedding、图像/音频、MCP、Skills、Text2SQL 等组织为可独立引入的 Maven 模块。提供统一的模型抽象接口与同步/流式 API，Agent 运行时含快照恢复、工具审批与持久化，生产侧含模型路由、重试、熔断与 OpenTelemetry 可观测。多数模块兼容 Java 8+，MCP 模块需 JDK 17+，通过 Maven 依赖引入。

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

- 统一 ChatModel/EmbeddingModel/ImageModel/RerankModel 抽象与同步/流式 API
- 持久化 Agent 运行时：快照恢复、工具审批、中间件与事件流
- RAG 全套构件：解析、分割、Embedding、向量存储、Rerank
- MCP 客户端与文件系统 Skills 加载、沙箱执行

## 适用场景

- 构建智能客服与企业知识库
- 用自然语言做数据分析（Text2SQL）
- Java 服务同时接入多家模型服务商
- 搭建插件化的 Agent 工具系统

## 场景标签

`Agent 框架` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L14: - **Unified model abstractions**: `ChatModel`, `EmbeddingModel`, `ImageModel`, `RerankModel`, and other interfaces 
> L17: - **Durable Agent runtime**: Provides snapshot recovery, tool approval, version-safe persistence, middleware, and e

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1056 --> 1070
    line [1057, 1059, 1060, 1061, 1062, 1063, 1065, 1064, 1065, 1066, 1069]
```

2026-11-24 1,057 → 2026-12-23 1,069（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `78c32692f17e` · [字段定义](../../DATASET.md)*
