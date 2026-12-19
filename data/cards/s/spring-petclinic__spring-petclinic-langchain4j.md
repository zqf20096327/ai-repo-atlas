# spring-petclinic/spring-petclinic-langchain4j

⭐ 27 · Java · Apache-2.0 · 推送 2026-10-28 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-langchain4j) · 组织维护

**Java 开发者的 LangChain4j 聊天机器人示例应用**

在 Spring Petclinic 兽诊应用中加入由生成式 AI 驱动的聊天机器人，演示如何将 AI/LLM 能力集成到 Java 应用中。通过统一的抽象层解耦 LLM 提供商（切换仅需 Maven profile 或 properties 配置），覆盖记忆、AI Services 声明式 API、系统提示、流式响应、函数调用、结构化输出与 RAG（启动时将兽医数据嵌入内存库，按 LLM 决策跳过检索）。支持 Maven/Gradle 构建，Ollama 本地模型下功能不完整。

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

- 统一抽象层，通过 Maven profiles 在 OpenAI/Azure OpenAI/Ollama 间切换
- RAG：启动时将兽医数据嵌入 InMemoryEmbeddingStore，LLM 驱动的条件检索路由
- 函数调用（@Tool 注解）、结构化输出、TokenStream 流式响应（SSE）
- 多用户会话记忆（MessageWindowChatMemory + @MemoryId）

## 适用场景

- 学习在 Java/Spring Boot 应用中用 LangChain4j 接入 LLM
- 参考在现有业务系统里加自然语言聊天入口（如查主人、加宠物、记就诊）
- 对比不同 LLM 提供商 starter 的接入方式
- 了解 RAG 与函数调用在 Java 侧的实现模式

## 场景标签

`聊天机器人` `RAG` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L11: This sample demonstrates how to **easily integrate AI/LLM capabilities into a Java application using LangChain4j**.
> L57: Spring Petclinic supports both `Maven` and `Gradle` build tools.
> L61: Switching between LLM is done using **Maven profiles**. Three Maven profiles are provided:

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-langchain4j 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-19"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-20 26 → 2026-12-19 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5fbfdf8d7faf` · [字段定义](../../DATASET.md)*
