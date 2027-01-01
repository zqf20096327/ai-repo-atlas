# CliMA/ClimaLand.jl

⭐ 76 · Julia · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CliMA/ClimaLand.jl) · [官网](https://clima.github.io/ClimaLand.jl/) · 组织维护

**面向科研的可模块化、GPU 兼容的陆面过程模拟模型**

CliMA 地球系统模型的陆面分量代码库，以 Julia 编写，可单独运行某个分量（如土壤水热）或组合运行集成模型（土壤+冠层+雪+土壤 CO2），支持单柱、区域、全球三种模拟尺度，可在 CPU 与 GPU 上运行。设计目标是为数据驱动的参数化方案提供支持。安装方式为 Julia Pkg.add，README 说明推荐 Julia 稳定版 v1.13.x，并附有对应论文与文档链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化设计：分量模型可独立运行或组成集成模型
- 支持单柱、区域、全球三种模拟范围
- CPU 与 GPU 兼容
- 提供 RichardsModel、EnergyHydrology、CanopyModel、SnowModel、SoilCO2Model 等分量模型

## 适用场景

- 模拟土壤水分与能量过程（可单独运行或集成冠层、雪模块）
- 开展全球或区域尺度的陆面过程模拟
- 在 GPU 环境下运行陆面模型实验

## 场景标签

 · 领域:气候/地球系统科学

## 证据(README 行号)

> L15: This is the repository of the CliMA land model code. Here are some notable features:
> L16: - ClimaLand has a modular design, models can be run as standalone (e.g., soil moisture/energy only) or integrated (
> L21: For more information, read our manuscript: Deck, Katherine, et al. "ClimaLand: A land surface model designed to ena

## 星数曲线

```mermaid
xychart-beta
    title "CliMA/ClimaLand.jl 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-12-02 74 → 2027-01-01 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0a02f06744bd` · [字段定义](../../DATASET.md)*
