# quarkiverse/quarkus-langchain4j

⭐ 325 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/quarkiverse/quarkus-langchain4j) · [官网](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html) · 组织维护

**给 Quarkus 开发者接入 LangChain4j 与 LLM 的扩展**

Quarkiverse 官方组织下的 Quarkus 扩展集合，用于在 Quarkus 应用中集成 LangChain4j，从而将 LLM 引入 Java 应用。功能包括声明式 AI services、多模型接入、工具调用、嵌入与文档存储集成、原生编译支持、可观测性栈集成及可插拔认证提供者。安装方式为在 Maven 项目中添加对应依赖，针对不同模型后端使用不同 artifact（如 OpenAI、Ollama 版本）。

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

- 声明式 AI services 与工具、嵌入支持
- 集成多种 LLM（OpenAI GPTs、Hugging Face、Ollama）
- 文档存储集成（Redis、Chroma、Infinispan）
- 原生编译与 Quarkus 可观测性栈集成

## 适用场景

- 在 Quarkus 应用中引入 LLM 能力
- 通过 Maven 依赖对接 OpenAI 或本地 Ollama 模型
- 结合文档存储构建检索相关应用

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L6: This repository contains Quarkus extensions that facilitate seamless integration between Quarkus and LangChain4j, en
> L12: - Declarative AI services

## 星数曲线

```mermaid
xychart-beta
    title "quarkiverse/quarkus-langchain4j 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 323 --> 326
    line [325, 324, 325, 324, 325, 325]
```

2026-11-25 325 → 2026-12-24 325（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `273e8e25587b` · [字段定义](../../DATASET.md)*
