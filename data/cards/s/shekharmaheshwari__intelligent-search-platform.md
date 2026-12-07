# shekharmaheshwari/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/shekharmaheshwari/intelligent-search-platform) · [官网](https://shekharmaheshwari.github.io/intelligent-search-platform/) · 个人维护

**自托管的混合搜索与 RAG 问答平台，面向控制 LLM 成本的团队**

自包含的搜索后端：从 REST API 与 sitemap 抓取内容索引进 Typesense，用可插拔模型生成向量嵌入（默认 Voyage AI，可在 UI 中切换 OpenAI/RexBERT 或任何 OpenAI 兼容端点），通过 RRF 融合 BM25 词法与语义检索结果，并提供 RAG 产品问答；规则式查询理解可在不需要时跳过 LLM 以降低成本。附带 Svelte 管理界面、V8 隔离中的 JavaScript 扩展管道、产品列表页 API 与基于曝光/点击分析的人气提升机制。登录默认关闭，Google Sheets 接入与 SSO 为可选附加项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RRF 融合 BM25 词法与余弦相似度语义检索
- 可插拔嵌入模型：Voyage AI/OpenAI/RexBERT/任意 OpenAI 兼容端点
- PyMiniRacer V8 隔离中的 JavaScript 扩展链，支持字段归一化与商品化规则
- 曝光/点击事件自动计算 popularity 提升排序，无需重建索引

## 适用场景

- 给电商站搭建产品列表页与跨集合商品搜索
- 为 REST API 或 sitemap 内容接入混合搜索
- 基于点击数据自动提升热门商品排序
- 自托管搜索问答并控制 LLM 调用成本

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: # Intelligent Search Platform (ISP)
> L11: A self-contained search backend that indexes content from REST APIs and sitemaps into Typesense, generates vector e
> L101: ISP fuses BM25 lexical and cosine-similarity semantic results using **Reciprocal Rank Fusion**:

## 星数曲线

```mermaid
xychart-beta
    title "shekharmaheshwari/intelligent-search-platform 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-12-07"]
    y-axis "stars" 5 --> 54
    line [9, 12, 17, 20, 23, 44, 48, 49, 50, 50]
```

2026-11-10 9 → 2026-12-07 50（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2e1aff3b4680` · [字段定义](../../DATASET.md)*
