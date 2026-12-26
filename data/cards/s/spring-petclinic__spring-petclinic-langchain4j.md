# spring-petclinic/spring-petclinic-langchain4j

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-langchain4j) · 组织维护

**Java 开发者的 LLM 集成示例：为 Petclinic 诊所加聊天机器人**

在经典 Spring Petclinic 诊所管理应用中加入基于 LangChain4j 的聊天机器人，用户可用自然语言查询与写入诊所数据。作为示例工程，演示统一抽象层切换 LLM 提供商、会话记忆、AI Services 声明式定义、流式输出、@Tool 函数调用、结构化输出，以及基于嵌入存储的 RAG（启动时注入兽医数据，可由 LLM 决定是否跳过检索）。支持 Maven/Gradle 构建，需 Java 17+；llama3.1 模型下功能不完整。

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

- 通过 Maven/Gradle profile 在 OpenAI、OpenRouter、Azure OpenAI、Ollama 间切换
- 演示 LangChain4j 的 Memory、AI Services、Streaming、@Tool 函数调用、结构化输出
- 基于 EmbeddingStore 的 RAG：启动时注入兽医数据，VetQueryRouter 由 LLM 决定是否跳过检索
- 聊天机器人可直接查询和操作 Petclinic 数据（如为宠物添加就诊记录）

## 适用场景

- 作为 Java 应用接入 LLM 的参考示例代码
- 演示如何在 Spring Boot 中实现 RAG 与函数调用
- 体验用自然语言操作诊所管理数据

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: This sample demonstrates how to **easily integrate AI/LLM capabilities into a Java application using LangChain4j**.
> L7: A chatbot using **Generative AI** has been added to the famous Spring Petclinic application.
> L8: This version uses the **LangChain4j project** and currently supports **OpenAI**, **OpenRouter** (free tier for demos

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-langchain4j 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-27 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `82c644f662f3` · [字段定义](../../DATASET.md)*
