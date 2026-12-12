# langchain4j/langchain4j-spring

⭐ 392 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/langchain4j/langchain4j-spring) · [官网](https://docs.langchain4j.dev/tutorials/spring-boot-integration) · 组织维护

**Spring Boot starters：以 Spring Bean 方式接入 LangChain4j**

为 LangChain4j（Java LLM 应用与 agent 开发库）提供 Spring Boot 集成 starter：通过 application.properties 配置模型与嵌入存储，用 @AiService 将 AI Services 声明为 Spring Bean 并注入模型、聊天记忆、工具与内容检索器。提供针对 Anthropic、OpenAI、Gemini、Ollama 等模型及 Milvus/Elasticsearch 等嵌入存储的多个 starter，支持 Spring Boot 3/4 两个变体，需 Java 17+，通过 Maven 依赖（BOM 管理版本）引入。面向使用 Spring 的 Java 开发者。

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

- @AiService 声明式将 AI Services 注册为 Spring Bean
- application.properties 配置化接入各模型与嵌入存储
- 覆盖 OpenAI/Anthropic/Gemini/Ollama 等 10+ 官方 starter
- 支持 Spring Boot 3 与 4 双变体，BOM 统一版本管理

## 适用场景

- 在 Spring Boot 应用中以依赖注入方式使用 LLM 模型
- 将 LangChain4j 的聊天记忆、工具、检索器整合进 Spring 体系
- 统一管理多个模型与向量存储的 starter 依赖版本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Spring Boot starters for LangChain4j, the Java library for building
> L4: applications and agents with large language models (LLMs).
> L7: The `langchain4j` starter lets you declare AI Services as Spring beans with `@AiService`, wired with your model,
> L25: |`langchain4j`|Declarative AI Services (`@AiService`); add it next to an integration starter|

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j-spring 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 390 --> 393
    line [391, 392, 392]
```

2026-12-03 391 → 2026-12-12 392（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9548db6b08b5` · [字段定义](../../DATASET.md)*
