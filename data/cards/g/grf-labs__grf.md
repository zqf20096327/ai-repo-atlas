# grf-labs/grf

⭐ 1,123 · C++ · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/grf-labs/grf) · [官网](https://grf-labs.github.io/grf/) · 组织维护

**为统计/计量研究者提供基于森林的异质性处理效应估计**

GRF 是一个 R 统计包，提供基于森林的非参数估计与推断方法：异质性处理效应估计（支持右删失结局、多处理臂、工具变量）、最小二乘回归、分位数回归与生存回归，支持缺失协变量。机制上采用 honest 估计（拆分与叶填充使用不同数据子集），并为回归与处理效应估计提供置信区间。通过 CRAN/conda 安装，源码安装需 C++17 编译器，Windows 需 RTools。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异质性处理效应估计，支持工具变量、多处理臂与右删失结局
- honest 估计机制与置信区间
- 分位数回归、生存回归与缺失协变量支持
- 提供构建新统计任务森林的框架与开发指南

## 适用场景

- 估计观测数据中的异质性处理效应
- 使用工具变量进行因果推断
- 含删失数据的生存分析建模
- 为新的统计任务定制森林算法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A package for forest-based statistical estimation and inference. GRF provides non-parametric methods for heterogeneo
> L9: In addition, GRF supports 'honest' estimation (where one subset of the data is used for choosing splits, and another

## 星数曲线

```mermaid
xychart-beta
    title "grf-labs/grf 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-03"]
    y-axis "stars" 1117 --> 1124
    line [1118, 1119, 1120, 1121, 1120, 1121, 1122, 1123, 1123]
```

2026-10-31 1,118 → 2026-12-03 1,123（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3bb3efb22b0d` · [字段定义](../../DATASET.md)*
