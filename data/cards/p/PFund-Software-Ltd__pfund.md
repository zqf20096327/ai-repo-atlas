# PFund-Software-Ltd/pfund

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**给个人交易者的量化交易框架：回测→训练→交易→监控**

以 Polars DataFrame 为中心的算法交易框架，采用基于 DAG 的组件架构（features/models/strategies 可自由组合），覆盖策略原型、向量化回测、沙盒/模拟/实盘交易到监控追踪的完整生命周期。提供 numba 加速的向量化回测（与 vectorbt 做过一致性测试），一等支持 pytorch/sklearn 做模型训练与模型回测，并可用单参数把组件转为 ray 并行 actor。当前仅支持向量化回测，事件驱动回测与实盘交易仍在开发中，实盘近期将聚焦 Hyperliquid 与 Interactive Brokers。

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

- numba 加速的向量化回测，与 vectorbt 做过 parity 测试并提供迁移指南
- 一等支持 pytorch 与 sklearn 的模型训练与模型回测
- features/models/strategies 的 LEGO 式 DAG 组件架构
- 单加 num_cpus 参数即可将组件转为 ray 并行 actor

## 适用场景

- 用 Polars DataFrame 做策略原型与向量化回测
- 训练机器学习模型并对模型做回测
- 同一套组件从回测切换到沙盒/模拟交易
- 用社区 marimo 模板分析回测结果

## 场景标签

`金融量化` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L23: `pfund` (/piː fʌnd/) is a **dataframe-centric** algo-trading framework built around [polars] with **a DAG-based com
> L34: - [x] **Deep Learning Native** ― First-class support for [pytorch] and [sklearn]

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-29"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69, 70, 70]
```

2026-11-30 69 → 2026-12-29 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `78c98aff8180` · [字段定义](../../DATASET.md)*
