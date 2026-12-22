# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向个人交易者的 Polars 量化交易框架：回测到实盘全流程**

以 Polars 为中心、基于 DAG 组件架构（features/models/strategies）的算法交易框架，覆盖策略原型、向量化回测、模拟/纸面/实盘交易到监控跟踪的全生命周期。支持将组件转为 ray 并行 actor，一等支持 pytorch 与 sklearn 做模型训练与模型回测。当前仅支持向量化回测，事件驱动回测与实盘交易仍在开发中，实盘近期仅支持 Hyperliquid。安装推荐用 uv 并设置依赖冷却期以降低供应链风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DAG 组件架构：features、models、strategies 可自由组合
- numba 加速的向量化回测，与 vectorbt 做过一致性测试
- 一等支持 pytorch 与 sklearn，支持模型回测
- 加一个 num_cpus 参数即可将组件转为 ray 并行 actor

## 适用场景

- 用 Polars DataFrame 做策略原型与向量化回测
- 训练机器学习模型后接入模型回测流程
- 研究加密货币或股票的量化交易策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: `pfund` bridges the gap between algo-trading, machine learning, and data engineering ― bringing modern tools like [
> L23: `pfund` (/piː fʌnd/) is a **dataframe-centric** algo-trading framework built around [polars] with **a DAG-based com
> L34: - [x] **Deep Learning Native** ― First-class support for [pytorch] and [sklearn]

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69, 69]
```

2026-11-23 69 → 2026-12-22 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `cae507ba6650` · [字段定义](../../DATASET.md)*
