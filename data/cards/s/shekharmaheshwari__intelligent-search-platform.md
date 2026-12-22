# shekharmaheshwari/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/shekharmaheshwari/intelligent-search-platform) · [官网](https://shekharmaheshwari.github.io/intelligent-search-platform/) · 个人维护

**自托管电商搜索后端：混合检索+意图分类+点击分析**

自包含的搜索后端，从 REST API、网站（sitemap/链接爬取/单页）、Google Sheets 和 Shopify 店铺抓取内容索引进 Typesense，用可插拔模型生成向量嵌入，对外暴露混合（词法+语义）检索。用 Reciprocal Rank Fusion 融合 BM25 与余弦相似度结果，支持 RRF 后的商品运营加权信号、V8 隔离沙箱中的 JavaScript 扩展管道、搜索管道多索引聚合、基于嵌入模型的 Tab 意图分类，以及基于点击/曝光事件的 popularity 自动加权。自带 Svelte 管理界面与公共 API，默认免登录运行。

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

- RRF 融合 BM25 词法与语义检索（0.7/0.3 权重）
- 可插拔嵌入模型：默认 Voyage AI，可选 OpenAI/RexBERT 或任意 OpenAI 兼容端点
- JavaScript 扩展在 PyMiniRacer V8 隔离沙箱中做字段规范化与运营规则
- 曝光/点击分析自动计算 popularity 加权，无需重建索引

## 适用场景

- 给 Shopify 店铺或网站内容搭建自托管搜索
- 商品列表页的多 tab 分类检索与容错自动补全
- 用点击数据自动提升热销商品的排序

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: A self-contained search backend that indexes content from REST APIs, websites (sitemap, followed links or a single p
> L110: ISP fuses BM25 lexical and cosine-similarity semantic results using **Reciprocal Rank Fusion**:
> L181: Classifies a search query into the most semantically relevant tab using the active embedding model. Reads `intent_

## 星数曲线

```mermaid
xychart-beta
    title "shekharmaheshwari/intelligent-search-platform 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-23 49 → 2026-12-22 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d64a6ede939b` · [字段定义](../../DATASET.md)*
