# langchain4j/langchain4j

⭐ 13,487 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/langchain4j/langchain4j) · [官网](https://docs.langchain4j.dev) · 组织维护

**给 Java 开发者构建 LLM 应用与 Agent 的统一 API 库**

面向 JVM 的开源 Java 库，为 20+ LLM 提供商与 40+ 向量存储提供统一 API，提供 AI Services、工具调用（含 MCP）、RAG、Agent 工作流、结构化输出、聊天记忆、护栏、可观测性与测试等构件。需 Java 17 及以上，以 Maven 依赖引入，可与 Quarkus、Spring Boot、Helidon、Micronaut、Jakarta EE 集成，社区集成位于独立仓库，约每三周发布一个次版本。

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

- 统一 API 覆盖 20+ LLM 提供商与 40+ 向量存储，切换无需重写代码
- 声明 Java 接口即可由库实现 AI Service，支持工具调用与 MCP
- Agent 工作流支持序列/循环/并行/条件、监督者、A2A 及可挂起恢复的运行
- 提供 Micrometer 指标、mock 模型单元测试与 model-as-judge 检查

## 适用场景

- 在 Spring Boot 或 Quarkus 企业 Java 应用中接入 LLM 能力
- 用 Java 接口声明 Agent 并让模型调用本地业务方法
- 为文档构建检索增强生成流水线
- 在 JVM 内运行嵌入模型并接入多种向量库

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: LangChain4j is an open-source Java library for building applications and agents powered by large language models
> L14: - **One API for many providers:** 20+ LLM providers and 40+ embedding (vector) stores. Switch between them without
> L16: - **Building blocks that feel like plain Java:** AI Services, tools, MCP, RAG, agents, guardrails, structured outpu

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 13270 --> 13506
    line [13289, 13371, 13387, 13391, 13394, 13401, 13405, 13406, 13411, 13413, 13421, 13424, 13426, 13430, 13433, 13437, 13445, 13447, 13453, 13455, 13460, 13470, 13478, 13480, 13484, 13487]
```

2026-11-07 13,289 → 2026-12-07 13,487（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `141ad19b5962` · [字段定义](../../DATASET.md)*
