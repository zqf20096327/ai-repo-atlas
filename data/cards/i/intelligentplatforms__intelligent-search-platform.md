# intelligentplatforms/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/intelligentplatforms/intelligent-search-platform) · [官网](https://intelligentplatforms.github.io/intelligent-search-platform/) · 组织维护

**面向电商与内容站点的自托管混合搜索后端平台**

自包含的搜索后端：从 REST API、网站（sitemap/链接抓取/单页）、Google Sheets、Shopify、AWS S3 等连接器拉取数据索引到 Typesense，用可插拔模型生成向量嵌入（默认 Voyage AI），以 RRF 融合 BM25 词法与语义检索，并提供编辑加权、搜索管道、目录/PLP API、拼写容错自动补全与基于点击事件的热度自动提升。附带 Svelte 管理界面、JS 扩展管线、站点构建器与订单应用，通过部署脚本或预构建 Docker 镜像运行。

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

- RRF 融合 BM25 词法与余弦相似度语义检索（0.7/0.3 权重）
- 可插拔嵌入模型：Voyage AI 默认，可选 OpenAI、RexBERT 或 OpenAI 兼容端点
- 四类编辑加权信号（featured/popularity/boost_queries）支持 SKU 级运营而不需重建索引
- PyMiniRacer V8 隔离沙箱中运行的 JavaScript 扩展管线

## 适用场景

- 为 Shopify 或 REST API 商品目录搭建站内混合搜索
- 用搜索管道聚合多个索引并生成带标签页的商品列表页
- 通过点击/曝光事件自动提升热门商品排名

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: A self-contained search backend that indexes content from REST APIs, websites (sitemap, followed links or a single 
> L121: ISP fuses BM25 lexical and cosine-similarity semantic results using **Reciprocal Rank Fusion**:

## 星数曲线

```mermaid
xychart-beta
    title "intelligentplatforms/intelligent-search-platform 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2027-01-01 50 → 2027-01-02 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6c4483023831` · [字段定义](../../DATASET.md)*
