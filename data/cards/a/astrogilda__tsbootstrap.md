# astrogilda/tsbootstrap

⭐ 98 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/astrogilda/tsbootstrap) · [官网](https://tsbootstrap.readthedocs.io/en/latest/) · 个人维护

**给时序分析者的自助法重采样与不确定性量化库**

tsbootstrap 是一个 Python 库，对时间序列与不等长面板数据提供块自助法、模型法与 wild 重采样，输出置信区间、预测区间与 conformal 校准。通过类型化的方法规范暴露统一入口 `bootstrap()`，支持 NumPy/pandas/Polars 输入，可选编译后端在生成重采样时流式计算统计量以降低内存。提供 sktime 适配器类与只读 MCP server 供 LLM agent/IDE 调用诊断与置信区间计算。需要 Python 3.10+；MCP 工具限制 500 观测与 500 次重复。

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

- 统一 `bootstrap()` 入口与类型化方法规范，覆盖 IID/移动/循环/平稳块等方法
- uq 层提供 EnbPI 与 ACI/AgACI/NexCP 等 conformal 校准的预测区间
- 可选编译后端流式 reduce，避免存储重采样路径张量
- 内置只读 MCP server，暴露两个诊断与置信区间工具

## 适用场景

- 对自相关时间序列统计量计算置信区间
- 为 sklearn 风格回归器生成预测区间并做漂移校准
- 在大规模不等长时间序列面板上计算分位数与尾部统计
- 通过 MCP 客户端对短序列做自助法诊断而不写 Python

## 场景标签

 · 领域:统计学/机器学习工具库

## 证据(README 行号)

> L3:  Fast, dependence-aware uncertainty for one time series or ten thousand.
> L34: `tsbootstrap` makes the sampling design explicit through typed method specifications,
> L107: The `uq` layer turns resampled series into prediction intervals. `forecast_intervals`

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c9d291affd6e` · [字段定义](../../DATASET.md)*
