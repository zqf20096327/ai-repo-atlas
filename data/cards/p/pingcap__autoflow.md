# pingcap/autoflow

⭐ 2,992 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/pingcap/autoflow) · [官网](https://tidb.ai) · 组织维护

**基于 GraphRAG 的对话式知识库工具，供网站构建问答搜索**

AutoFlow 是构建在 TiDB Vector、LlamaIndex 与 DSPy 之上的开源 GraphRAG 知识库工具。核心功能包括内置网站爬虫，可通过 sitemap 抓取官方与文档站点内容，提供 Perplexity 风格的对话式搜索页面；并以 JavaScript 代码片段形式嵌入网站右下角，对产品相关问题给出即时回答。部署采用 Docker Compose，官方建议 4 CPU 核与 8GB 内存，可选启用本地 embedding/reranker 模型服务。项目处于早期开发阶段，计划打包为 pip 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于知识图谱的 GraphRAG 检索问答
- 内置网站爬虫，通过 sitemap URL 抓取文档站点
- 可嵌入网站的 JavaScript 对话搜索组件
- 技术栈：TiDB 向量存储、LlamaIndex、DSPy、Next.js

## 适用场景

- 为产品文档站点搭建对话式搜索
- 将知识库问答窗口嵌入官网
- 把爬取的站点内容构建成可问答的知识库

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L17: AutoFlow is an open source graph rag (graphrag: knowledge graph rag) based knowledge base tool built on top of TiDB
> L24: 1. **Perplexity-style Conversational Search page**: Our platform features an advanced built-in website crawler, des
> L28: 2. **Embeddable JavaScript Snippet**: Integrate our conversational search window effortlessly into your website by 

## 星数曲线

```mermaid
xychart-beta
    title "pingcap/autoflow 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2986 --> 2997
    line [2987, 2988, 2989, 2990, 2992, 2994, 2991, 2992, 2993, 2994, 2995, 2996, 2992, 2991, 2990, 2991, 2992, 2992]
```

2026-11-29 2,987 → 2026-12-28 2,992（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6faace3ceb0f` · [字段定义](../../DATASET.md)*
