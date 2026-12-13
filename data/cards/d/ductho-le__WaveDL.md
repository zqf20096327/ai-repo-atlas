# ductho-le/WaveDL

⭐ 48 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/ductho-le/WaveDL) · 个人维护

**面向研究者的波形逆问题深度学习训练框架**

WaveDL 是一个基于 PyTorch 的深度学习框架，用于波类逆问题：将多维波形数据（1D/2D/3D）映射到物理量向量或稠密 2D 属性场。内置 20+ 架构（70+ 变体），支持多 GPU DDP 分布式训练、HPC 集群（SLURM/PBS）环境检测、物理约束训练、K 折交叉验证、训练断点恢复与 ONNX 导出。通过 pip 安装，附带 wavedl-gui 本地 Web 配置界面。迭代式波方程求解器（FWI）不包含在内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 20+ 架构（70+ 变体），覆盖 CNN/ResNet/ViT/SSM 等
- 多 GPU DDP 分布式训练与 HPC 集群自动检测（SLURM、PBS）
- 物理约束训练：强制边界、正性与方程约束
- 一键 ONNX 导出，兼容 LabVIEW/MATLAB/C++

## 适用场景

- 超声无损检测中从波形反演缺陷尺寸
- 地震勘探数据到地下速度场的稠密 2D 反演
- 生物医学组织弹性表征的回归建模
- HPC 集群上大规模分布式训练波形回归模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L29: WaveDL is a **deep learning framework** built for **wave-based inverse problems** — from ultrasonic NDE and geophys
> L41: - Seamless multi-GPU training on HPC clusters

## 星数曲线

```mermaid
xychart-beta
    title "ductho-le/WaveDL 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-12-12", "2026-12-13"]
    y-axis "stars" 47 --> 51
    line [49, 50, 49, 48, 48]
```

2026-11-14 49 → 2026-12-13 48（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `06c79df1e984` · [字段定义](../../DATASET.md)*
