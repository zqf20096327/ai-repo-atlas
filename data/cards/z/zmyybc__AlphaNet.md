# zmyybc/AlphaNet

⭐ 123 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/zmyybc/AlphaNet) · 组织维护 · 中文 README

**面向计算材料/化学科研的局域框架等变原子间势模型与工具链**

AlphaNet 是一个局域框架等变原子间势：从原子环境构建局域坐标系，用矩阵积态收缩交换多体信息，由标量能量微分得到力与应力。仓库包含平滑标量模型、训练与导出工具（alpha-train/alpha-freeze）、ASE 与 JAX 推理，以及 LAMMPS 集成（Kokkos ML-IAP 与 fix external）。提供多组预训练权重（MPtrj、OMat24、OMC25、AQCat25）与团队自建的 Zeolite 数据集；支持单 GPU 大体系分域加速，含千万原子级基准。代码遵循 GPL v3，权重采用 CC BY 4.0 或 CC BY-NC-SA 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MPtrj-sAlex、OMat24、OMC25、AQCat25 四组预训练权重及 alpha-download 命令
- ASE、JAX、TorchScript 三种推理途径与 LAMMPS 集成
- 单 GPU 分域加速引擎，基准含 10,077,696 原子硅体系
- 自建 Zeolite 数据集并在 Figshare 发布

## 适用场景

- 训练并导出材料体系的机器学习原子间势
- 用预训练权重预测周期晶体的能量、力与应力
- 在 LAMMPS 中运行大规模周期体系模拟
- 计算声子、弹性常数或热输运性质

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L7: AlphaNet is a local-frame equivariant interatomic potential. It builds a local frame from atomic environments and us
> L9: This repository includes the smooth scalar model, training and export tools, ASE and JAX inference, and LAMMPS integ
> L26: Use Python 3.10 or later. Install the PyTorch build suitable for your hardware. From a clean checkout, these comman

## 星数曲线

```mermaid
xychart-beta
    title "zmyybc/AlphaNet 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-31"]
    y-axis "stars" 121 --> 124
    line [122, 123, 123]
```

2026-12-01 122 → 2026-12-31 123（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fa5bbba0abff` · [字段定义](../../DATASET.md)*
