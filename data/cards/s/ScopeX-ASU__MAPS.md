# ScopeX-ASU/MAPS

⭐ 50 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/ScopeX-ASU/MAPS) · 组织维护

**面向光子器件研究者与设计者的 AI 逆向设计基础设施**

MAPS 是 DATE 2025 论文的官方实现，包含三个组件：MAPS-Data 生成多保真度光子器件仿真数据集（正向场、伴随场、S 参数等）；MAPS-Train 提供 AI 模型训练框架（神经算子模型、数据/物理驱动损失）；MAPS-InvDes 提供基于伴随法的逆向设计工具链，含 2D FDFD 与 3D FDTD 求解器、热-光协同仿真、制造变化鲁棒性优化。安装经 install.sh 完成，3D 工作流需 NVIDIA GPU/CUDA 12.8，并依赖特定 commit 的 fdtdx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三组件结构：MAPS-Data 数据生成、MAPS-Train 模型训练、MAPS-InvDes 逆向设计
- 支持 2D FDFD、3D FDTD-X、FEM 热求解器与近远场投影
- 支持深度学习代理模型加速逆向设计与物理/数据驱动损失
- 提供制造侵蚀/膨胀惩罚与随机变化鲁棒性优化、CUDA 子像素光栅化

## 适用场景

- 生成带标签的光子器件仿真数据集用于 AI 研究
- 训练神经算子模型预测 Maxwell 方程解
- 对波导弯曲、MMI、超表面等器件做逆向设计优化

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L54: Inverse design has emerged as a transformative approach for photonic device optimization, enabling the exploration 
> L58: **MAPS-Train** supports AI model training using MAPS-Data as datasets for AI-assisted photonic device simulation an
> L61: **MAPS-InvDes** is a framework with full support of simulation and adjoint-based inverse design. Users can use the 

## 星数曲线

```mermaid
xychart-beta
    title "ScopeX-ASU/MAPS 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-12-03"]
    y-axis "stars" 45 --> 51
    line [47, 46, 48, 49, 50, 50]
```

2026-10-31 47 → 2026-12-03 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `963d7f2197c8` · [字段定义](../../DATASET.md)*
