# hftsoi/symbolfit

⭐ 76 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/hftsoi/symbolfit) · [官网](https://hftsoi.github.io/symbolfit/) · 组织维护

**自动符号回归参数化建模库：为数据寻找闭式拟合函数**

SymbolFit 将三步串成流水线：PySR 符号回归搜索候选函数形式，LMFIT 重优化数值参数并经协方差矩阵给出不确定度估计，随后按 chi2/NDF、p-value、RMSE、R2 评分并输出 CSV 表与 PDF 图。面向实验高能物理分析开发，也适用于需要可解释参数模型的任意 1D/2D/高维数据集。README 提示：在同数据上挑选候选会使 in-sample p-value 偏乐观，需用独立验证数据或 holdout 得到诚实的拟合优度。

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

- PySR 符号回归搜索函数形式，无需预定义模板
- LMFIT 重优化参数并经协方差矩阵提供不确定度估计
- 批量候选函数按拟合优度评分，输出 CSV 与 PDF 图
- 支持自定义 PySR 算子与方程约束

## 适用场景

- 高能物理分析中拟合质量分布等参数化模型（如用于假设检验）
- 为数据寻找可解释的闭式函数形式而非黑盒模型
- 无输入误差时的非加权最小二乘拟合

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **SymbolFit automatically finds closed-form functions that fit your data with uncertainty estimation, no manual gues
> L11: SymbolFit was originally developed for experimental high-energy physics (HEP) analyses, but it works on any 1D, 2D,
> L15: 1. **Function search**: PySR (symbolic regression) explores combinations of mathematical operators to discover func

## 星数曲线

```mermaid
xychart-beta
    title "hftsoi/symbolfit 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-12-03 76 → 2027-01-02 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `989a6ba0a5b7` · [字段定义](../../DATASET.md)*
