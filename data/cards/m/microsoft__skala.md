# microsoft/skala

⭐ 280 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/skala) · [官网](https://aka.ms/dft) · 组织维护

**基于深度学习的 DFT 交换关联泛函，供量子化学计算用**

Microsoft Research AI for Science 开发的神经网络交换关联泛函，从电子密度特征预测交换关联能量，通过 PySCF/GPU4PySCF/ASE 接口在 SCF 计算中调用。模型约 38.5 万参数，采用消息传递与局部层学习局域与非局域效应；当前推荐版本 skala-1.1 使用逐原子打包网格与对称收缩。提供 Python 包及 C++/Fortran/C 的编译示例（libtorch/FTorch/GauXC），支持 GPU 与 CPU 两种运行路径，GPU 路径安装依赖与 CUDA 版本匹配的 wheel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 PySCF、GPU4PySCF、ASE 运行能量、力与几何优化计算
- 提供 C++/Fortran/C 经 libtorch、FTorch、GauXC 的编译集成示例
- 官方 .fun 模型文件加载前自动校验 SHA-256 哈希
- 提供 Pixi 锁定环境与性能基准工具

## 适用场景

- 在 DFT SCF 计算中使用神经交换关联泛函计算主族热化学与动力学
- 用 ASE 计算器做能量、力与几何优化工作流
- 把 Skala 泛函集成到第三方 DFT 代码（经 GauXC）

## 场景标签

 · 领域:计算化学/量子化学

## 证据(README 行号)

> L8: Skala is a neural network-based exchange-correlation functional for density functional theory (DFT), developed by Mi
> L20: 1. `skala/` is the only published Python package. It contains the runtime needed to load released checkpoints and u

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skala 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 273 --> 281
    line [274, 275, 276, 275, 276, 277, 278, 280, 280]
```

2026-11-27 274 → 2026-12-26 280（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `70015716be94` · [字段定义](../../DATASET.md)*
