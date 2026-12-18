# easystats/performance

⭐ 1,162 · R · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/easystats/performance) · [官网](https://easystats.github.io/performance/) · 组织维护

**给统计/回归模型使用者计算拟合质量指标的 R 包**

easystats 生态中的 R 包，提供模型质量与拟合优度指标的统一计算入口：R2（含混合模型的 conditional/marginal 变体）、ICC、RMSE、AIC/BIC、LOOIC 等，并可检查过离散、零膨胀、奇异拟合、异方差等诊断问题。支持线性、广义线性、混合效应及 Bayesian（rstanarm/brms）模型对象，提供 model_performance() 汇总、compare_performance() 比较与排名、check_model() 综合诊断图。通过 CRAN 安装，可视化依赖 see 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 r2()/icc() 接口覆盖线性、混合效应与 Bayesian 模型
- check_model() 输出六类诊断面板（后验预测、共线性、残差正态性等）
- compare_performance() 支持跨类型模型比较、排名与可视化
- test_performance()/test_bf 按嵌套与否自动选择检验方式

## 适用场景

- 论文中报告混合模型的 marginal/conditional R2 与 ICC
- 检查计数模型是否存在过离散或零膨胀
- 多个候选模型间用 AIC/BIC/R2 汇总表比较择优
- 回归建模后可视化检验模型假设

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: The primary goal of the **performance** package is to fill this gap and
> L17: to provide utilities for computing **indices of model quality** and
> L243: `model_performance()` computes indices of model performance for

## 星数曲线

```mermaid
xychart-beta
    title "easystats/performance 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1159 --> 1164
    line [1161, 1160, 1161, 1162, 1163, 1162, 1162]
```

2026-11-19 1,161 → 2026-12-18 1,162（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a8be2fc95dbf` · [字段定义](../../DATASET.md)*
