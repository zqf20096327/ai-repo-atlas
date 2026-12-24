# shekharmaheshwari/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/shekharmaheshwari/intelligent-search-platform) · [官网](https://shekharmaheshwari.github.io/intelligent-search-platform/) · 个人维护

**自托管电商搜索后端：混合检索+商品问答，控制 LLM 成本**

自包含的搜索后端，从 REST API、网站（sitemap/爬取链接）、Google Sheets 和 Shopify 商店索引内容到 Typesense，用可插拔模型生成向量嵌入（默认 Voyage AI，可选 OpenAI/RexBERT 或 OpenAI 兼容端点），暴露混合（词法+语义）搜索。基于 RRF 融合 BM25 与余弦相似度结果，叠加四个编辑位提升信号；带 Svelte 管理 UI、V8 沙箱中的 JavaScript 扩展流水线、意图标签页分类、点击/曝光分析自动提权，以及公开 API 端点。规则式查询理解可在不需要 LLM 时跳过调用。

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

- BM25 词法与向量语义结果经 Reciprocal Rank Fusion 融合（0.7/0.3 权重）
- 多种数据源连接器：REST、网站、Google Sheets（服务账号）、Shopify（增量刷新）
- PyMiniRacer V8 沙箱中链式运行 JavaScript 扩展做字段规范化与运营规则
- 搜索曝光/点击事件驱动 popularity 自动提升，无需重新嵌入或重建索引

## 适用场景

- 为电商站点搭建自托管的站内商品搜索与筛选页
- 通过扩展脚本做 SKU 级查询感知的运营提升
- 用分析数据定位零点击查询并补内容缺口

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: A self-contained search backend that indexes content from REST APIs, websites (sitemap, followed links or a single 
> L112: ISP fuses BM25 lexical and cosine-similarity semantic results using **Reciprocal Rank Fusion**:

## 星数曲线

```mermaid
xychart-beta
    title "shekharmaheshwari/intelligent-search-platform 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-25 49 → 2026-12-24 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ddb9e7a7e74c` · [字段定义](../../DATASET.md)*
