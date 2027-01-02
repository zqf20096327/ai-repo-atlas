# PFund-Software-Ltd/pfund

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向交易者的 Polars 算法交易框架，覆盖回测到实盘**

pfund 是围绕 polars 构建的 dataframe 中心算法交易框架，采用基于 DAG 的组件架构（features、models、strategies），覆盖策略原型、向量化回测、sandbox/paper 交易到监控追踪的全流程。深度学习方面支持 pytorch 与 sklearn 作为一等组件，可通过 num_cpus 参数将组件转为 ray 并行 actor。当前支持向量化回测，事件驱动回测与实盘交易仍在开发中，近期实盘将聚焦 Hyperliquid 与 Interactive Brokers。README 声明仅供教育与研究用途。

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

- 基于 polars 的 dataframe 中心工作流与 DAG 组件架构
- 向量化回测由 numba 加速，并提供与 vectorbt 的对等测试
- 支持 pytorch 与 sklearn，支持模型回测
- 通过 marimo notebook 模板共享回测分析

## 适用场景

- 用 Python 做股票/加密货币策略的向量化回测研究
- 在同一套组件上从回测过渡到 sandbox/paper 交易
- 将机器学习模型接入交易策略并做模型回测

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L23: `pfund` (/piː fʌnd/) is a **dataframe-centric** algo-trading framework built around [polars] with **a DAG-based com
> L34: - [x] **Deep Learning Native** ― First-class support for [pytorch] and [sklearn]

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69, 70, 70]
```

2026-12-03 69 → 2027-01-02 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a96a57a63335` · [字段定义](../../DATASET.md)*
