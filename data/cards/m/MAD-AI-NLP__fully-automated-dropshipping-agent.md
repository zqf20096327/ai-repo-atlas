# MAD-AI-NLP/fully-automated-dropshipping-agent

⭐ 12 · Python · 推送 2026-09-26 · [GitHub](https://github.com/MAD-AI-NLP/fully-automated-dropshipping-agent) · 组织维护

**为 dropshipping 商家自动发现趋势商品并发布 Shopify listing 的 agent 管线**

由 LangGraph 状态机编排的两层管线：Layer 1 通过 Apify actor 采集 Google Trends/TikTok/Instagram 多区域趋势信号，结合 CJ Dropshipping 供应商数据，用确定性加权评分加 LLM 判断筛选出可售商品短名单；Layer 2 接手生成 SEO 文案、成本分级加成定价、变体推导，并通过 Shopify REST/GraphQL Admin API 直接发布商品，全程无人工介入。两层均带跨运行去重状态，可由调度器定时无人值守运行。仓库仅含五层生产系统中的前两层，其余三层（订单履约、客服、动态定价）未公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多区域趋势发现（默认 US/Europe/Korea/Japan/LatAm/Africa，可配置）
- 确定性评分与 LLM 判断混合筛选，LLM 前后均有代码级 blocklist 兜底
- SEO listing 生成与 Shopify GraphQL 视频上传、变体自动推导
- 发现与发布两阶段的 TTL 去重注册表

## 适用场景

- 无人值守定时发现趋势商品并发布到 Shopify 店铺
- 按区域挖掘本地化选品机会
- 从供应商数据自动生成 SEO 文案与定价

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: An agentic, LangGraph-orchestrated system that discovers trending dropshipping
> L30:  Shopify-ready listings — SEO copy, pricing, processed media, variants —
> L133: - **LLM**: GPT-4o-mini via `langchain-openai`, used for trend normalization,

## 星数曲线

```mermaid
xychart-beta
    title "MAD-AI-NLP/fully-automated-dropshipping-agent 星数(近 6 点)"
    x-axis ["2026-10-23", "2026-10-24", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 13
    line [3, 4, 10, 11, 12, 12]
```

2026-10-23 3 → 2027-01-01 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8cb61e6b3579` · [字段定义](../../DATASET.md)*
