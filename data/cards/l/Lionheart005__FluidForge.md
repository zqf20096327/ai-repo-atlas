# Lionheart005/FluidForge

⭐ 20 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Lionheart005/FluidForge) · 个人维护

**为工程师用代码生成形状并跑 CFD 求解与自动优化**

面向计算工程的开源框架，用 C# 代码替代 CAD 程序定义参数化几何，串联 Gmsh/snappyHexMesh 网格划分、SU2/OpenFOAM 流场求解与贝叶斯优化循环，输出最优参数与可打印 STL。支持 2D/3D 外流、内流与分支血管管道路由，优化器可换（BoTorch/pymoo），配置走 JSON 与物理预设。Windows 端 PowerShell 脚本驱动，计算部署到 Ubuntu 服务器；预设标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码优先的参数化几何生成（PicoGK 体素、LEAP71_ShapeKernel 隐式管道、Planar2D）
- 多目标 Pareto 优化支持 BoTorch qLogNEHVI 与 pymoo NSGA-II
- 内置物理预设矩阵（External2D/3D、Internal3D）与文献对标数值
- 一键 Ubuntu 服务器部署脚本（Miniforge3、SU2、MPICH、Gmsh、.NET 9）

## 适用场景

- 为机翼、管道弯头等部件自动寻优外形参数并导出 STL
- 设计分支流道 manifold 与冷却通道
- 在无 CAD/GUI 依赖的流水线里跑 CFD 优化

## 场景标签

 · 领域:计算工程/流体仿真优化

## 证据(README 行号)

> L13: Then you decide what objective function (`Objectives` / `Fitness`) the algorithm should optimize for — plus optiona
> L32: FluidForge is a code-first optimization framework that couples parametric C# geometry generation (3D voxel modeling

## 星数曲线

```mermaid
xychart-beta
    title "Lionheart005/FluidForge 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 9 --> 21
    line [10, 18, 19, 20, 20]
```

2026-12-07 10 → 2026-12-18 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9c547d708256` · [字段定义](../../DATASET.md)*
