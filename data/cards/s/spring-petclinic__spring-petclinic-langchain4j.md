# spring-petclinic/spring-petclinic-langchain4j

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-langchain4j) · 组织维护

**给 Java 开发者演示用 LangChain4j 集成聊天机器人**

在 Spring Petclinic 兽诊应用上加入生成式 AI 聊天机器人的示例工程，基于 LangChain4j 构建。演示统一抽象层解耦 LLM 提供商、多用户会话记忆、@AiService 声明式 AI 服务、@Tool 函数调用、结构化输出、TokenStream 流式响应（SSE），以及基于嵌入存储的 RAG：启动时将兽医数据写入内存嵌入库，并可由 LLM 决定是否跳过检索。支持 Maven/Gradle 构建，通过 Maven profile 或 Spring profile 切换 LLM 提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、OpenRouter、Azure OpenAI、Ollama（部分）四种 LLM 提供商，默认 OpenAI
- 演示 RAG：启动时摄取兽医数据，LLM 决定是否检索（VetQueryRouter）
- @Tool 函数调用、结构化 Java POJO 输出、TokenStream 流式 SSE 响应
- MessageWindowChatMemory 多用户会话记忆

## 适用场景

- 参考该示例在 Java/Spring Boot 应用中接入 LLM 聊天能力
- 用自然语言查询和操作 Petclinic 数据（查主人、加宠物、记录就诊）
- 以 OpenRouter 免费档在不付费/不部署本地模型的情况下试用
- 学习 LangChain4j 的抽象层、工具调用与 RAG 用法

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: A chatbot using **Generative AI** has been added to the famous Spring Petclinic application.
> L8: This version uses the **LangChain4j project** and currently supports **OpenAI**, **OpenRouter** (free tier for demos
> L11: This sample demonstrates how to **easily integrate AI/LLM capabilities into a Java application using LangChain4j**.

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-langchain4j 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-27"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-28 26 → 2026-12-27 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e44e1d399ed` · [字段定义](../../DATASET.md)*
