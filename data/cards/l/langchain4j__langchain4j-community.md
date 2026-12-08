# langchain4j/langchain4j-community

⭐ 231 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/langchain4j/langchain4j-community) · [官网](https://docs.langchain4j.dev) · 组织维护 · 中文 README

**面向 Java 开发者的 LangChain4j 社区集成模块库**

LangChain4j 的官方配套仓库，托管由社区构建和维护的 50+ 集成模块，涵盖模型提供方、嵌入存储、聊天记忆存储、内容检索器、网页搜索引擎、文档加载/解析/转换器、代码与浏览器执行引擎、agent 工具及 MCP 等。所有模块实现统一的 LangChain4j 标准接口，可与核心模块互换使用；发布节奏独立于核心仓库，新集成先落地于此。版本以 `-beta<N>` 后缀发布，Java 17+，通过 Maven 依赖或 Spring Boot starter 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 社区集成模块：模型提供方、嵌入存储、聊天记忆、文档处理、MCP 等
- 实现统一 LangChain4j 接口，可与应用代码不变地互换
- 提供 Spring Boot 3/4 starter，自动配置 ChatModel、EmbeddingModel 等 bean
- 版本前缀与 LangChain4j 核心版本一一对应

## 适用场景

- 在 Java 项目中接入 Qwen 等 LLM 提供方
- 为 Spring Boot 应用添加聊天模型与嵌入存储集成
- 为 LangChain4j 应用扩展文档加载器、检索器或 MCP 能力

## 场景标签

 · 领域:LLM 基础设施/开发框架

## 证据(README 行号)

> L9: Community-driven integrations for LangChain4j: model providers, embedding stores, chat memory stores, tools, web sea
> L23:  core ones and can be swapped in and out without changing your application code.
> L44: Community modules are released with a `-beta<N>` suffix: APIs are generally stable, but occasional

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j-community 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 230 --> 232
    line [231, 231]
```

2026-12-03 231 → 2026-12-08 231（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `36e7bae02170` · [字段定义](../../DATASET.md)*
