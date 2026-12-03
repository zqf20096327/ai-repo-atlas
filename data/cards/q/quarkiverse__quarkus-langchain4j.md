# quarkiverse/quarkus-langchain4j

⭐ 324 · Java · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/quarkiverse/quarkus-langchain4j) · [官网](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html)

**面向 Quarkus 开发者的 LangChain4j 集成扩展，接入 LLM**

一组 Quarkus 扩展，用于在 Quarkus 应用中集成 LangChain4j 并接入大语言模型。提供声明式 AI 服务、工具调用、嵌入、文档存储集成（Redis/Chroma/Infinispan）、可插拔认证、与 Quarkus 可观测性栈集成以及原生编译支持。通过添加 Maven 依赖即可使用，针对不同 LLM 后端提供对应的扩展 artifact（如 openai、ollama）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 AI 服务与工具调用支持
- 集成多种 LLM（OpenAI GPT、Hugging Face、Ollama 等）
- 文档存储集成与嵌入支持
- 支持 GraalVM 原生编译与 Quarkus 可观测性栈

## 适用场景

- 在 Quarkus Java 应用中接入 LLM 服务
- 构建带工具调用与 RAG 文档存储的 AI 服务
- 将 AI 功能纳入 Quarkus 的指标与链路追踪体系

## 场景标签

`RAG` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: This repository contains Quarkus extensions that facilitate seamless integration between Quarkus and LangChain4j, en
> L13: - Integration with diverse LLMs (OpenAI GPTs, Hugging Faces, Ollama...)

## 星数曲线

```mermaid
xychart-beta
    title "quarkiverse/quarkus-langchain4j 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-03"]
    y-axis "stars" 323 --> 327
    line [325, 326, 325, 324, 324]
```

2026-10-31 325 → 2026-12-03 324（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `37a231cc8fd2` · [字段定义](../../DATASET.md)*
