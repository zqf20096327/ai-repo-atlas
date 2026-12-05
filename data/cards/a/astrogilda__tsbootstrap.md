# astrogilda/tsbootstrap

⭐ 98 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/astrogilda/tsbootstrap) · [官网](https://tsbootstrap.readthedocs.io/en/latest/) · 个人维护

**时序重采样与不确定性量化 Python 库：块自助法+共形预测**

面向时间序列（含不等长面板数据）的重采样与不确定性估计库：提供 IID、移动块、循环块、平稳块自助法及频率域相位随机化、AR/ARIMA/VAR/sieve 模型法等；通过 conf_int、forecast_intervals、EnbPIEnsemble 等接口生成置信区间与预测区间，含静态/滑动窗口/ACI/AgACI/NexCP 校准器。可选 numba 编译后端流式融合归约以降低内存；提供 sktime 适配器与只读 MCP 服务器（单系列≤500 观测、≤500 次重复）。需 Python 3.10+；共形模块需 scikit-learn，ARIMA 需 models extra。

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

- 统一入口 bootstrap() 配类型化方法规格，Politis-White 自动块长选择
- EnbPI 与自适应共形校准（ACI/AgACI/NexCP）预测区间
- 可选编译后端流式归约，面板 API 支持不等长序列
- 内置只读 MCP 服务器，供 LLM agent/IDE 调用诊断与区间计算

## 适用场景

- 对自相关时间序列估计统计量的置信区间
- 为 sklearn 回归器生成预测区间并做共形校准
- 对上万条不等长时间序列批量做融合统计
- 在 MCP 客户端中不写 Python 直接诊断序列并算自助置信区间

## 场景标签

 · 领域:统计/机器学习工具库

## 证据(README 行号)

> L3:  Fast, dependence-aware uncertainty for one time series or ten thousand.
> L107: The `uq` layer turns resampled series into prediction intervals. `forecast_intervals`
> L243: |Uncertainty quantification|`uq/`|classical confidence intervals (percentile, basic, studentized, BCa) via `conf_i

## 星数曲线

```mermaid
xychart-beta
    title "astrogilda/tsbootstrap 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-25", "2026-12-05"]
    y-axis "stars" 95 --> 99
    line [96, 97, 98, 98]
```

2026-11-02 96 → 2026-12-05 98（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0794da31b9ba` · [字段定义](../../DATASET.md)*
