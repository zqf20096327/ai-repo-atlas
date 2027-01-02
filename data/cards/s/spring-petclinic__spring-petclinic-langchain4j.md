# spring-petclinic/spring-petclinic-langchain4j

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-langchain4j) · 组织维护

**Java 开发者的 LangChain4j 集成示例：给 Petclinic 加聊天机器人**

在 Spring Petclinic 示例应用上集成由 LangChain4j 驱动的聊天机器人，用于演示如何在 Java 应用中接入 LLM 能力。机制包括：统一抽象层解耦 LLM/嵌入提供方、多用户对话记忆、@AiService 声明式 AI 服务、TokenStream 流式响应、@Tool 函数调用、结构化输出、基于向量嵌入的 RAG 检索兽医数据，以及 RAG 前置的内容审核。支持 OpenAI/OpenRouter/Azure OpenAI/Ollama（部分）作为提供方，通过 Maven/Gradle profile 切换；llama3.1 模型下功能不完整。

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

- 统一抽象层通过 application.properties 切换 LLM 提供方
- RAG：启动时将兽医数据摄入 InMemoryEmbeddingStore，LLM 决策是否跳过检索
- 函数调用（@Tool）、结构化输出、流式 SSE 响应
- OpenAI 审核模型在消息进入 RAG/记忆前做内容审核

## 适用场景

- 作为 Java 应用集成 LLM 的参考示例工程
- 用自然语言查询和操作诊所数据（查主人、加宠物、记录就诊）
- 体验 OpenRouter 免费模型或本地 Ollama 运行聊天机器人

## 场景标签

`聊天机器人` `RAG` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L11: This sample demonstrates how to **easily integrate AI/LLM capabilities into a Java application using LangChain4j**.
> L8: This version uses the **LangChain4j project** and currently supports **OpenAI**, **OpenRouter** (free tier for demos

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-langchain4j 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `74e01e651ae1` · [字段定义](../../DATASET.md)*
