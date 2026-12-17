# CliMA/Oceananigans.jl

⭐ 1,466 · Julia · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CliMA/Oceananigans.jl) · [官网](https://clima.github.io/OceananigansDocumentation/stable) · 组织维护

**面向海洋流体模拟研究者的 Julia 有限体积求解器**

Oceananigans 是 Julia 编写的海洋流体动力学软件包，用有限体积法求解非静力与静力 Boussinesq 方程，支持笛卡尔与球壳域的不可压缩流动模拟，可在 CPU 与 GPU 上运行。提供 NonhydrostaticModel、HydrostaticFreeSurfaceModel 等模型，WENO 等平流格式，以及多种垂向混合参数化方案；社区由学术界与工业界贡献者共同维护，附带文档、教程、示例脚本与性能基准面板，采用 MIT 许可。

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

- 有限体积法求解非静力/静力 Boussinesq 方程
- 同一份代码通过 CPU()/GPU() 切换在 Nvidia GPU 上运行
- 提供文档、教程、示例脚本与持续更新的性能基准
- 支持可微分工作流（Enzyme.jl/Reactant.jl 相关论文描述）

## 适用场景

- 运行二维/三维湍流与海洋对流的数值模拟实验
- 开展公里级全球海洋气候仿真研究
- 教学与科研中演示地球流体动力学数值方法

## 场景标签

 · 领域:气候/海洋科学计算

## 证据(README 行号)

> L44: Oceananigans is a fast, friendly, flexible software package for finite volume simulations of the nonhydrostatic
> L86: But there's more: loading CUDA.jl (via `using CUDA`) and changing `CPU()` to `GPU()` makes this code run on a CUDA-
> L144: * **Lee et al. (2026), "NORi: An ML-augmented ocean boundary layer parameterization".**

## 星数曲线

```mermaid
xychart-beta
    title "CliMA/Oceananigans.jl 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 1452 --> 1465
    line [1453, 1454, 1455, 1456, 1455, 1456, 1458, 1457, 1458, 1457, 1458, 1459, 1461, 1462, 1464, 1464]
```

2026-11-18 1,453 → 2026-12-17 1,464（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `56eea01b5b39` · [字段定义](../../DATASET.md)*
