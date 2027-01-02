# tradytics/eiten

⭐ 3,350 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/tradytics/eiten) · [官网](https://tradytics.com/docs/options-positioning?utm_source=github&utm_medium=about&utm_campaign=eiten) · 组织维护

**面向交易者的开源统计与算法投资组合构建工具包**

Tradytics 开源的 Python 工具包，实现四类组合策略：特征组合（Eigen Portfolios）、最小方差组合、最大夏普比率组合与遗传算法组合。用户编辑 stocks.txt 提供自选股票池后，运行 portfolio_manager.py 即可生成各策略的组合权重，并通过回测与样本外前向测试对比各组合与市场指数（如 QQQ/SPY）的表现；内置随机矩阵理论噪声过滤、蒙特卡洛价格模拟器与 Yahoo Finance 数据加载。要求 Python 3.11 虚拟环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种组合策略：特征组合、最小方差、最大夏普比率、遗传算法
- 随机矩阵理论过滤协方差矩阵噪声
- 回测与样本外前向测试框架，并与市场指数对比
- 基于历史收益的蒙特卡洛价格模拟

## 适用场景

- 用自选股票池构建并对比多种量化组合策略
- 对组合做样本外前向测试评估稳健性
- 用蒙特卡洛模拟组合未来价格路径

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L2: Eiten is an open source toolkit by Tradytics that implements various statistical and algorithmic investing strategie
> L41: python portfolio_manager.py --is_test 1 --future_bars 90 --data_granularity_minutes 3600 --history_to_use all --app
> L49: - **apply_noise_filtering**: This uses random matrix theory to filter out the covariance matrix from randomness thu

## 星数曲线

```mermaid
xychart-beta
    title "tradytics/eiten 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3335 --> 3351
    line [3336, 3337, 3339, 3340, 3342, 3343, 3344, 3345, 3346, 3345, 3346, 3345, 3344, 3345, 3348, 3349, 3350, 3350]
```

2026-12-04 3,336 → 2027-01-02 3,350（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `47979e92de14` · [字段定义](../../DATASET.md)*
