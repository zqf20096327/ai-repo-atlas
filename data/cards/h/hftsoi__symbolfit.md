# hftsoi/symbolfit

⭐ 76 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hftsoi/symbolfit) · [官网](https://hftsoi.github.io/symbolfit/) · 个人维护

**为数据分析者自动搜索闭式拟合函数的符号回归库**

SymbolFit 是一个 Python 库，为 1D/2D 及更高维数据自动搜索闭式参数化模型：PySR 做符号回归探索函数形式，LMFIT 重优化参数并经协方差矩阵提供不确定度估计，再按 chi2/NDF、p 值、RMSE、R2 评分，输出 CSV 候选表与 PDF 拟合图。起源于高能物理实验分析，输出可用于下游假设检验。支持 PyPI/conda 安装，PySR 算子与复杂度可配置，Julia 后端首次导入时自动安装。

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

- PySR 符号回归自动发现函数形式，无需预设模板
- LMFIT 重优化参数并提供协方差矩阵不确定度估计
- 自动评分（chi2/NDF、p-value、RMSE、R2）并输出 CSV 与 PDF 共 6 种文件
- 支持 1D/2D/更高维数据与自定义 PySR 算子配置

## 适用场景

- 高能物理分析中自动生成可用于假设检验的参数化模型
- 为实验数据寻找可解释的闭式拟合公式并估计参数不确定度
- 批量比较候选拟合函数的优度指标后选型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **SymbolFit automatically finds closed-form functions that fit your data with uncertainty estimation, no manual gues
> L15: 1. **Function search**: PySR (symbolic regression) explores combinations of mathematical operators to discover func
> L16: 2. **Re-optimization**: LMFIT re-optimizes the numerical parameters in each candidate function and provides uncerta

## 星数曲线

```mermaid
xychart-beta
    title "hftsoi/symbolfit 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-25 76 → 2026-12-24 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2004f934dd26` · [字段定义](../../DATASET.md)*
