# agents-flex/agents-flex

⭐ 1,062 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/agents-flex/agents-flex) · [官网](https://agentsflex.com) · 组织维护 · 中文 README

**Java 开发者的 AI 应用开发框架：组织 LLM 调用、Agent 与 RAG**

面向 Java 生态的轻量 AI 应用开发框架，将 LLM 调用、Tool Calling、Agent、RAG、向量库、Embedding、图像生成、音频、MCP、Skills、Text2SQL 等能力拆分为约 30 个 Maven 模块，开发者可按需组合，不锁定特定运行时或应用框架。核心模块兼容 Java 8+，可运行于纯 Java 或 Spring Boot；提供快照恢复、工具审批、持久化 Agent 运行时，以及模型路由、重试、负载均衡、熔断与 OpenTelemetry 可观测性等生产化机制。适合需要同时接入多家模型服务商的 Java 服务。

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

- 约 30 个 Maven 模块按需组合，核心兼容 Java 8+
- 持久化 Agent 运行时：快照恢复、工具审批、中间件与事件流
- 完整 RAG 组件链：文档解析、切分、Embedding、向量库与 Rerank
- ChatInterceptor 链式拦截与 ToolGroup 按轮次匹配工具集

## 适用场景

- 构建智能客服与企业知识库
- 自然语言数据分析（Text2SQL）
- 用 Java 服务同时接入多家模型服务商
- 搭建带工具审批与持久化的 Agent 工作流

## 场景标签

`RAG` `数据分析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agents-Flex is a lightweight AI application development framework for the Java ecosystem. It organizes LLM calls, To
> L9: It is suitable for building intelligent customer service, enterprise knowledge bases, natural-language data analysis
> L59: - Most modules: JDK 8+

## 星数曲线

```mermaid
xychart-beta
    title "agents-flex/agents-flex 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-12"]
    y-axis "stars" 1054 --> 1063
    line [1055, 1056, 1057, 1056, 1057, 1059, 1060, 1061, 1062, 1062]
```

2026-11-13 1,055 → 2026-12-12 1,062（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `919686ba7820` · [字段定义](../../DATASET.md)*
