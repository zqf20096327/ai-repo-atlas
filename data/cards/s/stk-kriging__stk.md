# stk-kriging/stk

⭐ 46 · MATLAB · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/stk-kriging/stk) · 组织维护

**Matlab/Octave 的 Kriging/高斯过程回归工具箱**

STK 是面向 Kriging（可解释为高斯过程先验的非参数贝叶斯方法）的 Matlab/Octave 工具箱，提供协方差函数（含平稳/非平稳/各向异性/广义协方差）、基于 REMAP 的协方差参数估计以及预测程序，并支持序贯与非序贯试验设计，主要面向计算机试验设计与分析（DACE），也可用于地统计学、机器学习等场景。提供两种发行形式：通用版（Matlab/Octave）与 Octave Forge 包；要求环境能编译 C mex 文件，针对中等规模数据集优化。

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

- 实现多种协方差函数（平稳/非平稳/各向异性/广义）
- REMAP 过程估计协方差参数，可纳入先验知识
- 提供序贯与非序贯试验设计工具
- 可用于实现 EGO 与 SUR 类贝叶斯优化算法

## 适用场景

- 计算机试验的设计与分析（DACE）
- 昂贵黑盒函数的贝叶斯优化（如实现 EGO）
- 地统计学插值与非参数回归
- 失效概率估计的序贯试验设计

## 场景标签

 · 领域:科研/机器学习/高斯过程

## 证据(README 行号)

> L35:  Description: The STK is a (not so) Small Toolbox for Kriging. Its
> L40:  Gaussian Process (GP) prior. The STK also provides tools
> L181:  3. The third part consists of prediction procedures. In its current

## 星数曲线

```mermaid
xychart-beta
    title "stk-kriging/stk 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-18", "2027-01-01"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-12-02 45 → 2027-01-01 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5381884ae99a` · [字段定义](../../DATASET.md)*
