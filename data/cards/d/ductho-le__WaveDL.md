# ductho-le/WaveDL

⭐ 49 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ductho-le/WaveDL) · 个人维护

**科研框架：波形反演问题的深度学习训练与回归**

面向波形反演问题的深度学习框架，覆盖超声无损检测、地球物理与生物组织表征，训练 1D/2D/3D 网络将波形测量映射为物理参数或稠密 2D 属性场。内置 20+ 架构（70+ 变体）、物理约束训练、多 GPU DDP 与 HPC 集群工作流、断点恢复与 ONNX 导出。通过 pip 或源码安装，附 WaveDL Studio 本地网页工作台。限制：不含波方程求解器，属监督式配对数据回归，稠密解码器显存占用较高。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ 架构、70+ 变体，含稠密 2D 场模型（unet_field、InversionNet）
- 多 GPU DDP 训练，自动检测 SLURM/PBS 等 HPC 环境
- 物理约束训练：边界、正值、方程约束
- 一键 ONNX 导出，兼容 LabVIEW/MATLAB/C++

## 适用场景

- 从超声/地震波形回归材料参数或 2D 弹性/速度场
- 在 HPC 集群上运行大规模分布式训练实验
- 将训练模型导出 ONNX 用于工业部署

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L29: WaveDL is a **deep learning framework** built for **wave-based inverse problems** across ultrasonic NDE, geophysics
> L41: - Multi-GPU DDP training on workstations and HPC clusters
> L77: Built for high-performance clusters:

## 星数曲线

```mermaid
xychart-beta
    title "ductho-le/WaveDL 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-16", "2027-01-02"]
    y-axis "stars" 47 --> 50
    line [49, 48, 49, 49]
```

2026-12-03 49 → 2027-01-02 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `be3090b5741c` · [字段定义](../../DATASET.md)*
