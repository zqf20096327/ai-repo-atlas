# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向个人交易者的 Polars 算法交易框架，覆盖回测到监控**

pfund 是以 Polars DataFrames 为中心的算法交易框架，采用 DAG 架构组织 features、models、strategies 三类组件，覆盖策略原型、向量化回测、沙盒/模拟交易到监控追踪的流程。机器学习方面提供 PyTorch 与 sklearn 的一等支持，组件可通过 num_cpus 参数转为 Ray 并行 actor。当前仅支持向量化回测，事件驱动回测与实盘交易仍在开发中；README 声明仅用于教育与研究用途。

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

- 基于 Polars 的 dataframe-centric 工作流与 DAG 组件架构（features/models/strategies）
- numba 加速的向量化回测，与 vectorbt 做过一致性测试
- PyTorch 与 sklearn 一等支持，模型可参与回测
- 组件加 num_cpus 参数即变为 Ray 并行 actor

## 适用场景

- 用机器学习模型做股票/加密行情的策略回测
- 用同一套组件从原型推进到沙盒、模拟交易
- 把交易研究数据放入本地数据湖做量化研究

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
    x-axis ["2026-11-25", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69, 69]
```

2026-11-25 69 → 2026-12-24 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c7f7bb9faeb5` · [字段定义](../../DATASET.md)*
