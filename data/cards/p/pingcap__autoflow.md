# pingcap/autoflow

⭐ 2,989 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pingcap/autoflow) · [官网](https://tidb.ai) · 组织维护

**基于 GraphRAG 与 TiDB 向量存储的对话式知识库工具**

AutoFlow 是构建在 TiDB Vector、LlamaIndex 与 DSPy 之上的开源知识图谱 RAG 工具：内置网站爬虫可抓取官方文档站点并通过 sitemap 抓取建立索引，提供 Perplexity 风格的对话式搜索页面，用户可直接获得基于知识库的回答；另提供可嵌入网站的 JavaScript 代码片段，在站点角落以对话窗口形式响应产品相关问题。通过 Docker Compose 部署（要求 4 CPU 核与 8GB 内存），README 声明项目仍处早期开发阶段，后续计划发布为 Python 包并以 pip 安装。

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

- 基于知识图谱的 GraphRAG，底层使用 TiDB Vector 存储
- 内置网站爬虫，支持通过 sitemap URL 抓取文档站点
- 可嵌入网站的 JavaScript 对话搜索组件
- 技术栈含 LlamaIndex（RAG 框架）与 DSPy

## 适用场景

- 为官方文档站点搭建对话式搜索问答
- 在自家网站右下角嵌入产品问答窗口
- 基于自有知识库构建 GraphRAG 问答系统

## 场景标签

`聊天机器人` `RAG` `知识图谱` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L17: AutoFlow is an open source graph rag (graphrag: knowledge graph rag) based knowledge base tool built on top of TiDB
> L24: 1. **Perplexity-style Conversational Search page**: Our platform features an advanced built-in website crawler, des

## 星数曲线

```mermaid
xychart-beta
    title "pingcap/autoflow 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2976 --> 2990
    line [2978, 2977, 2982, 2983, 2984, 2985, 2987, 2988, 2989, 2989]
```

2026-11-01 2,978 → 2026-12-04 2,989（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `3247ca575a65` · [字段定义](../../DATASET.md)*
