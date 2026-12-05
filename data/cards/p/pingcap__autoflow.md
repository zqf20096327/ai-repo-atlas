# pingcap/autoflow

⭐ 2,989 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/pingcap/autoflow) · [官网](https://tidb.ai) · 组织维护

**基于 GraphRAG 的对话式知识库工具**

AutoFlow 是基于 TiDB Vector、LlamaIndex 与 DSPy 构建的开源 GraphRAG 知识库工具。提供 Perplexity 风格的对话式搜索页面，内置网站爬虫可通过 sitemap 抓取官网与文档站点内容；支持生成 JavaScript 代码片段，将对话搜索窗口嵌入到网站中即时响应产品相关问题。通过 Docker Compose 部署，要求 4 CPU 核与 8GB 内存，可选启用本地嵌入/重排模型 profile。README 声明项目处于早期开发阶段，后续计划打包为 pip 包。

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

- 基于知识图谱的 GraphRAG 知识库问答
- 内置爬虫通过 sitemap 抓取官网/文档站点
- JavaScript 代码片段嵌入网站的对话搜索窗口
- 技术栈：TiDB Vector + LlamaIndex + DSPy + Next.js

## 适用场景

- 为官网和文档站搭建对话式搜索
- 将问答窗口嵌入产品网站回答用户提问
- 基于自有知识库构建 RAG 问答服务

## 场景标签

`聊天机器人` `文档问答` `RAG` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L17: AutoFlow is an open source graph rag (graphrag: knowledge graph rag) based knowledge base tool built on top of TiDB
> L24: 1. **Perplexity-style Conversational Search page**: Our platform features an advanced built-in website crawler, des
> L28: 2. **Embeddable JavaScript Snippet**: Integrate our conversational search window effortlessly into your website by 

## 星数曲线

```mermaid
xychart-beta
    title "pingcap/autoflow 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 2976 --> 2990
    line [2978, 2977, 2982, 2983, 2984, 2985, 2987, 2988, 2989, 2989]
```

2026-11-02 2,978 → 2026-12-05 2,989（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `716bfa176922` · [字段定义](../../DATASET.md)*
