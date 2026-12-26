# langchain4j/langchain4j-community

⭐ 230 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/langchain4j/langchain4j-community) · [官网](https://docs.langchain4j.dev) · 组织维护 · 中文 README

**LangChain4j 社区维护的 Java LLM 集成模块集合**

为 Java 库 LangChain4j 提供社区维护的集成模块：模型提供方、向量存储、聊天记忆存储、内容检索器、搜索引擎、文档加载与解析器、代码/浏览器执行引擎、工具、MCP 服务器及 Spring Boot starter。每个模块实现统一的 LangChain4j 接口（ChatModel、EmbeddingStore 等），可与主仓库模块互换使用而不改代码。版本号跟随主库前两位，模块以 -beta 结尾，API 可能出现破坏性变更。需 Java 17+（ArcadeDB 模块需 21+），通过 Maven BOM 管理版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口设计：社区模块与主仓库模块可互换替换
- 覆盖模型、向量库、记忆存储、检索器、MCP 服务器等模块类型
- 提供 Spring Boot 3.x/4.x starter 自动装配 ChatModel 等 Bean
- 通过 langchain4j-community-bom 统一管理模块版本

## 适用场景

- 在 Java 应用中通过统一接口接入多家 LLM 与向量库
- 用 Spring Boot starter 快速装配 LLM 相关 Bean
- 为 LangChain4j 应用添加社区维护的文档解析与检索能力

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: Community-maintained integrations for LangChain4j, the Java library for
> L11: This repository contains model providers, embedding stores, chat memory stores, content retrievers, web search engi
> L13: starters. Each module implements the standard LangChain4j interfaces (`ChatModel`, `EmbeddingModel`, `EmbeddingStor

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j-community 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-26"]
    y-axis "stars" 229 --> 232
    line [231, 230, 230]
```

2026-12-03 231 → 2026-12-26 230（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `736e55e1a570` · [字段定义](../../DATASET.md)*
