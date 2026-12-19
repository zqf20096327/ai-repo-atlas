# crystal-data/num.cr

⭐ 163 · Crystal · MIT · 推送 2026-09-03 · [GitHub](https://github.com/crystal-data/num.cr) · 组织维护

**Crystal 语言的科学计算库：Tensor、线性代数与自动微分**

以纯 Crystal 编写的科学计算核心库，核心数据结构是 N 维 Tensor，支持切片、变异、置换、规约、广播运算与 C/Fortran 两种存储布局；线性代数依赖 BLAS/LAPACK 实现，GPU 例程依赖 OpenCL/ClBlast；Num::Grad 提供纯 Crystal 的自动微分，Num::NN 在其上提供构建神经网络接口；einsum 爱因斯坦求记可简化复杂张量收缩。以 shard 方式安装，部分功能需第三方系统库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- N 维 Tensor 数据结构，支持切片/变异/广播/视图
- 线性代数例程基于 BLAS 与 LAPACK，GPU 例程基于 OpenCL/ClBlast
- Num::Grad 纯 Crystal 自动微分，Num::NN 辅助构建神经网络
- Einsum 爱因斯坦记法实现优化的张量收缩

## 适用场景

- 在 Crystal 项目中处理 N 维数值数组与线性代数运算
- 用 Num::Grad/Num::NN 构建和训练小型神经网络
- 在 OpenCL 设备上运行 GPU 加速的张量运算

## 场景标签

 · 领域:科学计算/机器学习库

## 证据(README 行号)

> L6: Num.cr is the core shard needed for scientific computing with Crystal
> L22: `Num.cr` aims to be a scientific computing library written in pure Crystal.
> L153: `Num::Grad` provides a pure-crystal approach to find derivatives of

## 星数曲线

```mermaid
xychart-beta
    title "crystal-data/num.cr 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 162 --> 164
    line [163, 163]
```

2026-12-18 163 → 2026-12-19 163（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `07c71932ec04` · [字段定义](../../DATASET.md)*
