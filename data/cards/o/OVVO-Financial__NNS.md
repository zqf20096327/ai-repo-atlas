# OVVO-Financial/NNS

⭐ 116 · Lean · 推送 2026-12-07 · [GitHub](https://github.com/OVVO-Financial/NNS) · [官网](https://github.com/OVVO-Financial/NNS/blob/NNS-Beta-Version/examples/index.md) · 组织维护

**基于偏矩的非线性非参数统计 R 包**

NNS 以偏矩（渐近逼近 f(x) 面积的方差基本元素）为基础，为违反对称性、线性或分布假设的真实数据提供非线性分析工具集，功能覆盖数值积分/微分、聚类、非线性相关、因果分析、非线性回归与分类、ANOVA、季节性与自回归建模及蒙特卡洛采样等。它是 Viole 与 Nawrocki (2013) 同名专著的配套 R 包，第二版书籍在线提供；核心数学声明在 Lean 4 中经机器验证，CI 用 lake build --wfail 重建全部证明。安装走 CRAN 或 GitHub 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于偏矩的非线性回归、分类、聚类与因果分析等统计功能集
- 核心数学在 Lean 4 + Mathlib 中形式化验证，未完成证明会使 CI 失败
- 配套教材《Nonlinear Nonparametric Statistics》及分章视频与在线第二版

## 适用场景

- 对不满足对称/线性/分布假设的数据做非线性回归与分类
- 计量经济学中的相关性、因果与季节性分析
- 对照教材章节学习偏矩方法并复现示例

## 场景标签

 · 领域:统计学/计量经济学

## 证据(README 行号)

> L11:  - Nonlinear Regression & Classification
> L49: Please see https://github.com/OVVO-Financial/NNS/blob/NNS-Beta-Version/examples/index.md for basic partial moments 

## 星数曲线

```mermaid
xychart-beta
    title "OVVO-Financial/NNS 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-15", "2026-11-23", "2026-12-09"]
    y-axis "stars" 113 --> 117
    line [114, 115, 116, 116]
```

2026-11-10 114 → 2026-12-09 116（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e9a7ac671df7` · [字段定义](../../DATASET.md)*
