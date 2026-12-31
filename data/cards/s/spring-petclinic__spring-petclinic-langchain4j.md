# spring-petclinic/spring-petclinic-langchain4j

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-langchain4j) · 组织维护

**演示如何在 Java 应用中接入 LLM 的 Spring Boot 示例**

在经典 Spring Petclinic 应用基础上加入 LangChain4j 驱动的聊天机器人，作为演示如何在 Java 应用中集成 LLM 能力的示例工程。通过统一抽象层解耦 LLM/embedding 实现，演示 Memory、AI Services、系统提示词、流式输出、Function calling、结构化输出与 RAG（启动时向量化兽医数据）等机制。支持 Maven/Gradle 构建，需 Java 17+，LLM 供应商通过 Maven profile 与 Spring profile 切换；默认 OpenAI，llama3.1 模型下功能不完全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一抽象层，仅靠 application.properties 即可切换 LLM 供应商
- 演示 RAG：InMemoryEmbeddingStore 存储兽医数据，LLM 决定是否跳过检索
- 支持 Function calling（@Tool 注解）与 Java POJO 结构化输出
- OpenRouter 提供免费演示档位，无需付费 OpenAI 账号或本地 Ollama

## 适用场景

- 作为参考示例，学习如何在 Java/Spring Boot 项目中接入 LangChain4j
- 试用自然语言查询与管理宠物诊所数据的聊天机器人
- 比较不同 LLM 供应商（OpenAI/OpenRouter/Azure/Ollama）在示例中的配置方式

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: This sample demonstrates how to **easily integrate AI/LLM capabilities into a Java application using LangChain4j**.
> L8: This version uses the **LangChain4j project** and currently supports **OpenAI**, **OpenRouter** (free tier for demos

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-langchain4j 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-02 26 → 2026-12-31 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0f1a5bbc5af2` · [字段定义](../../DATASET.md)*
