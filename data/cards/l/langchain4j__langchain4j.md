# langchain4j/langchain4j

⭐ 13,502 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/langchain4j/langchain4j) · [官网](https://docs.langchain4j.dev) · 组织维护

**Java 开发者构建 LLM 应用与 agent 的 JVM 框架**

面向 JVM 的开源 Java 库，用于构建由大语言模型驱动的应用与 agent。提供覆盖 20+ LLM 提供商和 40+ 向量存储的统一 API，核心构件包括 AI Services（声明 Java 接口由框架实现）、工具调用与 MCP、RAG 管道、agent 工作流（可暂停/持久化/恢复）、结构化输出、聊天记忆、guardrails、可观测性与测试支持。需 Java 17 或更新版本，与 Quarkus、Spring Boot、Helidon、Micronaut、Jakarta EE 集成，通过 Maven 依赖引入。README 声明其并非 Python LangChain 的移植，API 与发布周期独立。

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

- 统一 API 覆盖 20+ LLM 提供商与 40+ 向量存储，可切换实现而不改代码
- AI Services：声明 Java 接口由框架实现，支持结构化输出与流式 token
- 工具调用与 MCP 服务器工具接入，agent 工作流支持挂起、持久化与恢复
- RAG 管道从 Easy RAG 到全定制，含文档加载、切分、嵌入与检索

## 适用场景

- 在 Spring Boot 或 Quarkus 企业 Java 项目中接入大模型能力
- 用 Java 接口声明式地实现工具调用 agent
- 为文档构建检索增强生成（RAG）问答流程
- 在不同 LLM 提供商之间切换而无需重写代码

## 场景标签

`Agent 框架` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: LangChain4j is an open-source Java library for building applications and agents powered by large language models
> L14: - **One API for many providers:** 20+ LLM providers and 40+ embedding (vector) stores. Switch between them without
> L17:  chat memory, observability and testing support.

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 13391 --> 13512
    line [13401, 13405, 13406, 13411, 13413, 13421, 13424, 13426, 13430, 13433, 13437, 13445, 13447, 13453, 13455, 13460, 13470, 13478, 13480, 13484, 13487, 13489, 13499, 13502]
```

2026-11-13 13,401 → 2026-12-12 13,502（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8eafcf18840c` · [字段定义](../../DATASET.md)*
