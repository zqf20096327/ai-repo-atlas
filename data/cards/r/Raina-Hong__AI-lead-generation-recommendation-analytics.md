# Raina-Hong/AI-lead-generation-recommendation-analytics

⭐ 56 · Jupyter Notebook · 推送 2026-08-25 · [GitHub](https://github.com/Raina-Hong/AI-lead-generation-recommendation-analytics) · [官网](https://public.tableau.com/views/AI-lead-generation-recommendation-analytics/Dashboard1ExecutiveOverviewDashboard?:language=zh-CN&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) · 个人维护

**面向 SMB 卖家的电商线索生成与推荐策略分析项目**

基于 96K+ 条 Olist 巴西电商公开数据构建的端到端分析项目，覆盖数据清洗（DuckDB+Python）、合成行为漏斗（浏览→点击→加购→询盘→购买）、意图分类、线索打分、三种推荐策略对比与离线 A/B 实验评估，并产出 LLM 风格的卖家下一步行动建议与三套 Tableau 仪表盘。原始数据不含真实点击流，行为漏斗与实验结果由业务规则合成，定位为作品集原型而非生产级因果实验。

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

- 合成行为漏斗与意图分类层（7 类用户意图）
- 三种推荐策略对比：热度、品类偏好、意图感知
- LLM 风格 Seller Action 层，生成 15,000 条卖家行动建议
- 离线 A/B 实验框架与显著性检验

## 适用场景

- 学习电商线索打分与推荐策略的完整分析流程
- 参考作品集项目的产品分析叙事与仪表盘设计
- 离线模拟评估推荐策略的漏斗指标提升

## 场景标签

`推荐系统` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: > **TL;DR:** Engineered an end-to-end AI-assisted lead generation and recommendation platform on **96K+ Olist e-com
> L152: Builds an inspectable intent classification layer across major user intent categories, including `ready_to_purchas
> L158: Creates a lead scoring framework and trains proxy machine learning models to validate rule consistency and identif

## 星数曲线

```mermaid
xychart-beta
    title "Raina-Hong/AI-lead-generation-recommendation-analytics 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 58
    line [31, 56, 56]
```

2026-12-31 31 → 2027-01-02 56（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7ad3acd7be51` · [字段定义](../../DATASET.md)*
