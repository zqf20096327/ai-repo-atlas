# adolfintel/BlueHour

⭐ 4 · Shell · 推送 2026-12-05 · [GitHub](https://github.com/adolfintel/BlueHour) · 个人维护

**在现代硬件上运行老 Nvidia 经典 Techdemo 的修复项目**

数字保存类项目，将约 2003-2008 年的 19 个 Nvidia 官方技术演示移植到现代 Linux 硬件运行。这些演示依赖当年驱动中的私有 OpenGL 扩展与非标准 DirectX API，在现代系统上无法正确运行；项目通过为 Wine、Mesa Zink 和 DXVK 打补丁，用现代 Vulkan API 实现所需特性，且不修改原演示代码，补丁在内存或自制驱动层应用。部分演示提供宽屏、原生分辨率、解锁帧率等可选增强版。仅支持 Linux，依赖 Vulkan GPU、Wine 与 Zenity。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 19 个 GeForce FX 至 GTX 200 时代的 Nvidia techdemo
- 通过 Wine/Mesa Zink/DXVK 补丁用 Vulkan 实现旧有私有特性
- 部分演示提供宽屏、原生分辨率、抗锯齿等可选增强版
- 不修改原始演示代码，补丁在内存或驱动层应用

## 适用场景

- 在现代 Linux 电脑上重温经典 Nvidia 技术演示
- 数字保存与复古图形技术研究者研究早期 GPU 特性
- 用宽屏原生分辨率等增强模式体验老演示

## 场景标签

 · 领域:图形/数字保存

## 证据(README 行号)

> L4: This project aims to bring **Vintage Nvidia Techdemos** to modern hardware, with a focus on correctness and future-p
> L64: This project was developed entirely by me and a local instance of Qwen 3.8 Flash Next, using period-correct hardwar

## 星数曲线

```mermaid
xychart-beta
    title "adolfintel/BlueHour 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-07 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9d6f9ce26705` · [字段定义](../../DATASET.md)*
