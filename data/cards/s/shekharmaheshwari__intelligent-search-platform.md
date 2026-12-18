# shekharmaheshwari/intelligent-search-platform

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/shekharmaheshwari/intelligent-search-platform) · [官网](https://shekharmaheshwari.github.io/intelligent-search-platform/) · 个人维护

**自托管的电商站内 AI 搜索后端：混合检索+RAG 问答，控制 LLM 成本**

一个自包含的搜索后端：通过 REST/sitemap/Google Sheets 连接器抓取内容索引进 Typesense，用可插拔嵌入模型（默认 Voyage AI，可选 OpenAI、RexBERT 或任意 OpenAI 兼容端点）生成向量，以 RRF 融合 BM25 词法与语义检索，并叠加四个编辑加权信号。附带 Svelte 管理界面、PyMiniRacer V8 沙箱中的 JavaScript 扩展管线、基于搜索事件自动计算 popularity 的分析模块与 PLP/目录级 API。docker compose 一键部署，登录默认关闭。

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

- RRF 融合 BM25 与语义检索（0.7/0.3 加权），叠加 is_featured/popularity 等 4 个编辑信号
- V8 沙箱 JavaScript 扩展系统，按 run_order 链式执行字段映射与营销规则
- 基于 embedding 的自配置 Tab 意图检测，无需硬编码关键词
- 搜索点击分析自动回写 popularity 提升热门文档，无需重建索引

## 适用场景

- 为电商站点搭建带 PLP 标签页与自动补全的站内搜索
- 接入自有商品 API 或 sitemap 构建混合检索搜索服务
- 通过点击分析自动优化商品排序与发现内容缺口
- 通过 SKU 级 boost 规则做搜索营销干预

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: A self-contained search backend that indexes content from REST APIs and sitemaps into Typesense, generates vector em
> L109: ISP fuses BM25 lexical and cosine-similarity semantic results using **Reciprocal Rank Fusion**:

## 星数曲线

```mermaid
xychart-beta
    title "shekharmaheshwari/intelligent-search-platform 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-12-18"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-19 48 → 2026-12-18 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e2bbcd56ba7a` · [字段定义](../../DATASET.md)*
