# langchain4j/langchain4j-spring

⭐ 395 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/langchain4j/langchain4j-spring) · [官网](https://docs.langchain4j.dev/tutorials/spring-boot-integration) · 组织维护

**LangChain4j 的 Spring Boot starters：在 Spring 应用中接入 LLM**

为 LangChain4j（Java LLM 应用与 agent 开发库）提供的一组 Spring Boot starters。通过 application.properties 配置模型与嵌入存储，`langchain4j` starter 支持以 `@AiService` 将 AI Services 声明为 Spring bean，并接入模型、聊天记忆、工具与内容检索器 bean。每个 starter 提供 Spring Boot 3 与 Spring Boot 4 两种变体，需 Java 17 及以上，版本以 `-beta` 结尾；另含基于 Spring RestClient 的 HTTP 客户端与支持 Reactor 类型的 `langchain4j-reactor` 模块。通过 Maven 坐标（`dev.langchain4j`）引入，可导入 BOM 统一管理版本。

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

- `@AiService` 注解将 AI Services 声明为 Spring bean
-  starters 从 application.properties 配置模型与嵌入存储
- 提供 Spring Boot 3 与 Spring Boot 4 两种变体
- langchain4j-reactor 支持 Flux/Mono 返回类型

## 适用场景

- 在 Spring Boot 服务中以声明式方式接入 LLM 模型
- 将聊天记忆、工具与检索器作为 bean 装配进 AI Services
- 在 Java 应用中构建基于 LLM 的 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Spring Boot starters for LangChain4j, the Java library for building
> L7: The `langchain4j` starter lets you declare AI Services as Spring beans with `@AiService`, wired with your model,

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j-spring 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 390 --> 396
    line [391, 392, 393, 394, 395, 395]
```

2026-12-04 391 → 2027-01-02 395（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `31f5d7dd87b5` · [字段定义](../../DATASET.md)*
