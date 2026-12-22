# shekharmaheshwari/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/shekharmaheshwari/intelligent-search-platform) · [官网](https://shekharmaheshwari.github.io/intelligent-search-platform/) · 个人维护

**自托管的电商站内搜索后端：混合检索加可插拔嵌入模型**

面向自建搜索场景的后端平台：从 REST API、网站（sitemap/链接抓取/单页）、Google Sheets 和 Shopify 店铺抓取内容写入 Typesense，用可插拔模型生成向量嵌入（默认 Voyage AI，UI 可切换 OpenAI、RexBERT 或任意 OpenAI 兼容端点），以 RRF 融合 BM25 词法与语义结果，并叠加四个编辑类排序信号。附带 Svelte 管理界面、V8 沙箱中的 JavaScript 扩展管线、公开搜索 API，以及基于点击/曝光事件的自动人气度加权。登录默认关闭，Google Sheets 接入与 SSO 为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+向量的 RRF 混合检索（0.7/0.3 权重融合公式公开）
- 可插拔嵌入模型：Voyage AI 默认，OpenAI/RexBERT/OpenAI 兼容端点可选
- V8 沙箱内运行的 JavaScript 扩展链（字段映射、运营加权规则）
- 基于搜索曝光与点击事件的 popularity 自动加权，无需重嵌入

## 适用场景

- 给 Shopify 店铺或产品目录接入站内混合搜索
- 通过管理界面做 SKU 级运营加权与多索引搜索管道
- 用标签页意图检测把查询路由到对应产品列表页

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: A self-contained search backend that indexes content from REST APIs, websites (sitemap, followed links or a single p
> L58: |**Editorial boost**|Per-document ranking signals (`popularity`, `is_featured`, `boost_queries_equal`, `boost_queri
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c6c2187c09bd` · [字段定义](../../DATASET.md)*
