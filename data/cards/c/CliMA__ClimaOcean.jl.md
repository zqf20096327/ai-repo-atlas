# CliMA/ClimaOcean.jl

⭐ 66 · Julia · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/CliMA/ClimaOcean.jl) · [官网](https://clima.github.io/ClimaOceanDocumentation/stable/) · 组织维护

**面向海洋科研的全球海洋-海冰耦合模拟 Julia 库**

基于 Oceananigans 构建的 Julia 包，运行 OMIP-2 全球海洋-海冰耦合模拟，使用 NumericalEarth.jl 的海洋、海冰与耦合组件，由 JRA55-do 再分析数据驱动，在 eORCA 网格上支持 1 度、1/4 度与 1/12 度三种分辨率配置。各分辨率共享 CATKE 垂直混合、海冰模型与盐度恢复等设置；模拟输出表面场、三维场与全局积分，支持 checkpoint 续跑。配合 Makie/GeoMakie 提供 32 种与观测数据对比的图表，test 目录含配置与回归测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种分辨率（OneDegree/QuarterDegree/TwelfthDegree）的 OMIP-2 生产级配置
- checkpoint 机制支持 run!(simulation; pickup = true) 断点续跑
- 32 种模拟-观测对比图表（WOA、ECCO、HadISST、RAPID 等数据集）
- 所有配置项通过 OMIPConfiguration 关键字参数可调

## 适用场景

- 运行 OMIP-2 全球海洋-海冰比较模拟实验
- 将模拟结果与多种观测数据集绘制偏差对比图
- 在不同分辨率网格上配置并重启长时程海洋模拟

## 场景标签

 · 领域:地球科学/海洋气候模拟

## 证据(README 行号)

> L3: ClimaOcean runs the global ocean--sea ice simulations of the Ocean Model Intercomparison Project (OMIP-2) with the
> L30: The simulation writes surface fields, three-dimensional fields and global integrals, and checkpoints from which

## 星数曲线

```mermaid
xychart-beta
    title "CliMA/ClimaOcean.jl 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-10-28 66 → 2026-11-30 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ab62746d3e82` · [字段定义](../../DATASET.md)*
