# easystats/performance

⭐ 1,160 · R · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/easystats/performance) · [官网](https://easystats.github.io/performance/) · 组织维护

**R 包：为回归/混合模型计算拟合质量与性能指标**

easystats 生态中的 R 包，统一计算模型质量与拟合优度指标：R²（含边际/条件 R²、贝叶斯 R²）、ICC、RMSE、AIC/BIC、LOOIC 等，并提供过离散、零膨胀、奇异拟合、异方差等假设检查函数，check_model() 可输出综合诊断图；model_performance() 汇总指标，compare_performance() 支持多模型对比与排序，test_performance() 依据模型是否嵌套自动选择检验。支持线性、广义线性、混合效应及 Bayesian（stanreg/brmsfit）模型。通过 CRAN 与 R-universe 安装。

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

- 统一的 r2()/icc() 支持混合效应与贝叶斯模型（含边际/条件 R²）
- check_overdispersion()/check_zeroinflation()/check_singularity()/check_heteroscedasticity() 等假设检查
- model_performance() 汇总 AIC、BIC、RMSE、ICC、LOOIC 等指标
- compare_performance() 多模型对比与综合指数排序

## 适用场景

- 回归建模后计算并报告 R²、ICC 等拟合指标
- 混合效应模型诊断奇异拟合、过离散与零膨胀
- 多个候选模型之间比较 AIC/BIC 并排序
- 论文中引用 citation('performance') 获取引文信息

## 场景标签

 · 领域:统计学/数据分析工具

## 证据(README 行号)

> L16: The primary goal of the **performance** package is to fill this gap and
> L242: `model_performance()` computes indices of model performance for

## 星数曲线

```mermaid
xychart-beta
    title "easystats/performance 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1159 --> 1164
    line [1161, 1162, 1163, 1162, 1163, 1162, 1160, 1160]
```

2026-12-02 1,161 → 2027-01-01 1,160（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `19c92dcb1541` · [字段定义](../../DATASET.md)*
