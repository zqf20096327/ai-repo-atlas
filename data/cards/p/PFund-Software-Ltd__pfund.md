# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向散户交易者的 Polars 量化交易框架，覆盖回测到实盘**

以 Polars 为核心的算法交易框架，采用基于 DAG 的组件架构（features、models、strategies），覆盖策略原型、向量化回测、模拟/纸面交易到实盘交易与监控的完整流程。支持 tick/秒/分钟级数据回测，兼容任意 ML 框架训练模型，提供 LEGO 式策略与模型组合机制，改一行代码即可从回测切换到实盘。数据工作由姊妹库 pfeed 承担；目前实盘交易短期仅支持 Hyperliquid，事件驱动回测仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

-  dataframe 为中心、DAG 组件架构（features/models/strategies）
- ML-framework agnostic：可接入用户自选框架训练模型
- LEGO 式策略与模型嵌套组合
- 回测与实盘仅改一行代码切换

## 适用场景

- 用 tick/秒/分钟数据做向量化回测验证策略
- 接入自选 ML 框架训练并部署交易模型
- 从回测无缝切换到 Hyperliquid 实盘交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L21: `pfund` (/piː fʌnd/) is a **dataframe-centric** algo-trading framework built around [Polars] with **a DAG-based com
> L33: - [x] Trains machine learning models using your favorite frameworks, i.e. PFund is **ML-framework agnostic**
> L25: > - `pfund` currently supports **vectorized backtesting** (event-driven backtesting and live trading are in progres

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69, 69]
```

2026-11-21 69 → 2026-12-20 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `878f4fe2d04e` · [字段定义](../../DATASET.md)*
