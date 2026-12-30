# langchain4j/langchain4j

⭐ 13,579 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/langchain4j/langchain4j) · [官网](https://docs.langchain4j.dev) · 组织维护

**Java 开发者在 JVM 上构建 LLM 应用与 agent 的库**

面向 JVM 平台的 Java 库，提供覆盖 20+ LLM 提供商与 40+ 向量存储的统一 API，用于构建 LLM 驱动的应用与 agent。关键机制包括：声明 Java 接口由库自动实现的 AI Services、工具调用与 MCP、可定制的 RAG 管线、agent 工作流（可挂起/持久化/恢复）、结构化输出、guardrails、聊天记忆、可观测性与模型即评判的测试支持。需要 Java 17 或更新版本；-beta 模块与 @Experimental API 仍可能变化。多数集成由社区在 langchain4j-community 仓库维护。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 37,445 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)

## 能力要点

- 20+ LLM 提供商与 40+ 嵌入向量存储的统一 API，切换无需重写代码
- AI Services：声明 Java 接口由库实现，方法可返回对象或 token 流
- 工具调用与 MCP、agent 工作流（顺序/循环/并行、supervisor、A2A）
- 支持 Quarkus、Spring Boot、Helidon、Micronaut、Jakarta EE 集成

## 适用场景

- 用 Java 接口快速接入 LLM 并实现工具调用
- 在 Spring Boot / Quarkus 应用中集成 RAG 与聊天记忆
- 构建带 guardrails 与可观测性的 LLM agent 工作流
- 在 JVM 内运行嵌入模型，接入多种向量存储

## 场景标签

`Agent 框架` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: LangChain4j is an open-source Java library for building applications and agents powered by large language models
> L19: - **One API for many providers:** 20+ LLM providers and 40+ embedding (vector) stores. Switch between them without
> L21: - **Building blocks that feel like plain Java:** AI Services, tools, MCP, RAG, agents, guardrails, structured outpu

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13443 --> 13591
    line [13455, 13460, 13470, 13478, 13480, 13484, 13487, 13489, 13499, 13502, 13504, 13507, 13512, 13518, 13522, 13527, 13529, 13532, 13540, 13546, 13553, 13561, 13564, 13568, 13570, 13579]
```

2026-12-01 13,455 → 2026-12-30 13,579（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `aad5c8e99fb2` · [字段定义](../../DATASET.md)*
