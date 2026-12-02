# chotanansub/autotrend

⭐ 10 · Python · MIT · 推送 2026-02-02 · [GitHub](https://github.com/chotanansub/autotrend) · [官网](https://chotanansub.github.io/autotrend/) · 个人维护

**时间序列局部线性趋势分解的 Python 库**

AutoTrend 是一个从单变量时间序列中提取局部线性趋势的 Python 库。其机制为迭代式焦点方法：每个焦点区域只训练一个线性回归模型，向前延伸趋势线并通过预测误差识别转折点，逐步细分高误差区域，自动发现趋势边界。相比传统滑动窗口方法减少模型训练次数。可通过 pip 或源码安装，提供 Google Colab 演示，输出包含趋势标记、预测值、模型列表与过程日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个焦点区域仅训练一个线性回归模型，通过误差细化趋势分段
- 自动发现趋势边界，无需预定义变点
- 输出包含各迭代的模型、日志与预测值，可解释、可视化
- 可调参数：窗口大小、迭代上限、误差百分位阈值等

## 适用场景

- 对时间序列做趋势分解并定位趋势变化点
- 以较低计算成本替代逐点滑动窗口回归
- 需要可解释线性分段（显式斜率与截距）的分析
- 在 Colab 中快速试用趋势提取流程

## 场景标签

 · 领域:数据科学/时间序列分析

## 证据(README 行号)

> L11: **AutoTrend** is a lightweight, iterative method for extracting local linear trends from time series data. Unlike t
> L49: AutoTrend uses an **iterative, focus-based approach**:

## 星数曲线

```mermaid
xychart-beta
    title "chotanansub/autotrend 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a2dcda5acb83` · [字段定义](../../DATASET.md)*
