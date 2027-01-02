# easystats/performance

⭐ 1,160 · R · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/easystats/performance) · [官网](https://easystats.github.io/performance/) · 组织维护

**R 包：计算回归模型质量与拟合指标（R2、ICC、AIC 等）**

easystats 生态中的 R 包，用于计算模型质量与拟合优度指标，包括 R2、RMSE、ICC、AIC、BIC、LOOIC 等，并提供检查模型过离散、零膨胀、奇异拟合、异方差、共线性等诊断函数。支持线性、广义线性、混合效应及贝叶斯（stanreg/brmsfit）等多种模型对象，可汇总多模型比较结果并排序，可视化依赖 see 包。发布于 CRAN，开发版在 R-universe；另有独立的 Python 移植版 checkmodel。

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

- 通用 r2()/icc() 函数覆盖混合效应与贝叶斯回归模型
- check_model() 一次输出六类模型假设诊断图
- model_performance()/compare_performance() 汇总并排序多模型指标
- test_performance() 根据模型是否嵌套自动选择检验

## 适用场景

- 回归建模后检查假设是否满足
- 统计建模中比较多个候选模型的拟合优度
- 论文中报告混合模型的边际/条件 R2 与 ICC

## 场景标签

 · 领域:统计学/数据分析

## 证据(README 行号)

> L16: The primary goal of the **performance** package is to fill this gap and
> L246: `model_performance()` computes indices of model performance for

## 星数曲线

```mermaid
xychart-beta
    title "easystats/performance 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1159 --> 1164
    line [1161, 1162, 1163, 1162, 1163, 1162, 1160, 1160]
```

2026-12-03 1,161 → 2027-01-02 1,160（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0b1e58782878` · [字段定义](../../DATASET.md)*
