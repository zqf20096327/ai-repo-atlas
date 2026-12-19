# CliMA/Oceananigans.jl

⭐ 1,467 · Julia · MIT · 推送 2026-12-19 · [GitHub](https://github.com/CliMA/Oceananigans.jl) · [官网](https://clima.github.io/OceananigansDocumentation/stable) · 组织维护

**海洋流体力学模拟 Julia 库：CPU/GPU 上求解 Boussinesq 方程**

基于 Julia 的有限体积海洋流体模拟软件包，求解非静力与静力 Boussinesq 方程，支持直角坐标与球壳域，可在 CPU 与 NVIDIA GPU（经 CUDA.jl）上运行。面向科研与教学用户，通过注册 Julia 包安装，附稳定版与开发版文档、教程、示例脚本、性能基准面板与社区讨论渠道。开发由学界与工业界贡献者社区驱动，测试基础设施由 atdepth 与 Climate Modeling Alliance 提供。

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

- 有限体积求解非静力/静力 Boussinesq 方程，支持 Cartesian 与球壳域
- 改 CPU() 为 GPU() 即可在 CUDA 支持的 NVIDIA GPU 上运行
- WENO 平流等方案与多种参数化闭合方案（CATKE、ML 增强的 NORi）
- 提供文档、教程、示例库与持续运行的性能基准面板

## 适用场景

- 运行二维/三维湍流与海洋对流数值模拟
- 开展公里级分辨率全球海洋气候模拟
- 海洋边界层混合等参数化方案的训练与测试
- 科研与教学中使用 GPU 加速流体动力学仿真

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L44: Oceananigans is a fast, friendly, flexible software package for finite volume simulations of the nonhydrostatic
> L45: and hydrostatic Boussinesq equations on CPUs and GPUs.
> L86: But there's more: loading CUDA.jl (via `using CUDA`) and changing `CPU()` to `GPU()` makes this code run on a CUDA-

## 星数曲线

```mermaid
xychart-beta
    title "CliMA/Oceananigans.jl 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1453 --> 1467
    line [1454, 1455, 1456, 1455, 1456, 1458, 1457, 1458, 1457, 1458, 1459, 1461, 1462, 1464, 1466, 1466]
```

2026-11-20 1,454 → 2026-12-19 1,466（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ad9cbb34b515` · [字段定义](../../DATASET.md)*
