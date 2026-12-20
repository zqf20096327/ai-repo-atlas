# mist-medical/MIST

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/mist-medical/MIST) · 组织维护

**给医学影像研究者的 3D 分割端到端训练推理框架**

面向 3D 医学图像分割的 Python 框架，覆盖从 NIfTI 原始数据到训练模型与评估预测的完整流程：自动分析数据生成配置（间距、归一化、patch/batch 大小）、默认五折交叉验证、PyTorch DDP 多 GPU 训练、滑动窗口推理、测试时增强与多模型集成、JSON 定义的后处理及 BraTS 风格结果排名。内置 nnU-Net、MedNeXt、SwinUNETR-V2 等 8 种架构与 8 种损失函数；CPU 也可完整运行，提供 Colab 在线演示与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- analyze→preprocess→train→evaluate→predict 全流程 CLI 命令
- 自动配置：从数据选择 spacing、归一化、patch 与 batch 大小
- 8 种架构（nnU-Net/MedNeXt/SwinUNETR-V2 等）与 8 种损失函数
- 支持 NVIDIA CUDA、AMD ROCm 与纯 CPU，含 CPU 训练

## 适用场景

- 对 NIfTI 格式医学影像数据集训练分割模型
- 用多模型集成与后处理提升推理输出
- 在新数据上批量运行推理生成预测
- 在无 GPU 的笔记本上跑通完整流程

## 场景标签

 · 领域:医学影像/深度学习

## 证据(README 行号)

> L8: MIST is a simple, scalable, end-to-end framework for 3D medical image
> L74: - **Multi-GPU training** via PyTorch DDP on NVIDIA CUDA or AMD ROCm; uses all

## 星数曲线

```mermaid
xychart-beta
    title "mist-medical/MIST 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-03", "2026-12-16", "2026-12-20"]
    y-axis "stars" 55 --> 59
    line [58, 56, 57, 58, 58]
```

2026-11-21 58 → 2026-12-20 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4c5e80dc21f9` · [字段定义](../../DATASET.md)*
