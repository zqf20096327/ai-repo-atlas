# ThomasVitale/modular-rag

⭐ 76 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ThomasVitale/modular-rag) · 个人维护

**面向 Java 开发者的模块化 RAG 架构模式示例集**

基于 Spring AI 与 Ollama 展示模块化 RAG 架构模式的示例代码集合。应用运行时从 Ollama 推理服务器获取模型（本地无服务器时由 Arconia Dev Services 自动拉起），可选接入 Tavily Search API；底层通过 Testcontainers 自动启动 PostgreSQL、Langfuse 可观测平台和 Docling Serve 实例。前置要求 Java 25 与 Podman/Docker，提供 Gradle bootRun 与 Arconia CLI 两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 展示模块化 RAG 架构模式的 Spring AI 示例代码
- Ollama 服务可本地已有或由 Arconia Dev Services 自动启动
- 自动拉起 PostgreSQL、Langfuse、Docling Serve（Testcontainers）
- 可选集成 Tavily Search API

## 适用场景

- 学习用 Spring AI 构建模块化 RAG 应用的架构模式
- 搭建带可观测平台的 Java RAG 示例环境
- 参考检索增强生成与网络搜索结合的实现方式

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L3: Samples showing architectural patterns for Modular RAG using Spring AI and Ollama.
> L5: ## Pre-requisites

## 星数曲线

```mermaid
xychart-beta
    title "ThomasVitale/modular-rag 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-11-27 75 → 2026-12-26 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0f2164f9dd85` · [字段定义](../../DATASET.md)*
