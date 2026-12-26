# CliMA/ClimaAtmos.jl

⭐ 135 · Julia · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/CliMA/ClimaAtmos.jl) · [官网](https://clima.github.io/ClimaAtmos.jl/dev/) · 组织维护

**面向科研的 GPU 全球大气模拟模型，支持数据同化与机器学习校准**

CliMA 地球系统模型中的大气分量：在立方球网格与单柱网格上求解可压缩大气运动方程，包含湍流与对流参数化（PROPHET/EDMF）、云微物理（0 至 2 矩方案）与 RRTMGP 辐射传输，支持 ERA5 初始条件与强迫、NetCDF/HDF5 诊断输出、断点续算与检查点。以注册的 Julia 包形式分发，同一代码库可运行于 CPU 与 NVIDIA GPU，通过脚本或 YAML 配置仿真。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一代码库运行 CPU 与 NVIDIA GPU
- 全局立方球与单柱配置（BOMEX、DYCOMS、RICO 等标准个例）
- YAML/脚本可组合配置，NetCDF 与 HDF5 诊断输出
- 作为 CliMA 地球系统模型组件，与 ClimaCore.jl、ClimaCoupler.jl 等集成

## 适用场景

- 运行全球或单柱大气模拟实验
- 结合数据同化与机器学习进行参数校准
- 基于 ERA5 初始条件进行过程研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: The atmosphere model of the CliMA Earth System Model: a GPU-capable global atmosphere model designed for calibration
> L7: ClimaAtmos.jl solves the compressible equations of atmospheric motion on cubed-sphere and column grids, with physics

## 星数曲线

```mermaid
xychart-beta
    title "CliMA/ClimaAtmos.jl 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-26"]
    y-axis "stars" 133 --> 136
    line [134, 135, 135]
```

2026-11-27 134 → 2026-12-26 135（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a7be3a14073f` · [字段定义](../../DATASET.md)*
