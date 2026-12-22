# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向个人交易者的机器学习就绪算法交易框架**

以 polars 为中心、采用 DAG 组件架构（features/models/strategies）的算法交易框架，覆盖从策略原型与向量化回测，到 sandbox/paper/实盘交易，再到监控与追踪的完整生命周期。机器学习侧提供 pytorch 与 sklearn 的一等支持，支持模型回测，组件可通过 num_cpus 参数转为 ray 并行 actor。当前支持向量化回测，事件驱动回测与实盘交易仍在开发中；实盘近期将聚焦 Hyperliquid 与 Interactive Brokers。声明仅供教育与研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 向量化回测经 numba 加速，与 vectorbt 做过一致性对齐测试
- DAG 组件架构：features、models、strategies 可自由组合
- pytorch/sklearn 一等支持，含模型回测流程
- 组件可经 num_cpus 参数转为 ray 并行 actor

## 适用场景

- 用 polars DataFrame 搭建并回测量化策略
- 训练模型并对其做回测评估
- 在回测、sandbox、paper、实盘间复用同一套策略组件

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a100b62b62b2` · [字段定义](../../DATASET.md)*
