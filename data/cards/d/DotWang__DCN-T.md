# DotWang/DCN-T

⭐ 48 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DotWang/DCN-T) · 组织维护

**高光谱图像分类论文 DCN-T 的官方 PyTorch 实现**

论文《DCN-T: Dual Context Network with Transformer for Hyperspectral Image Classification》(TIP 2023) 的官方 PyTorch 实现，面向图像级高光谱图像分类，使用 ImageNet 预训练与 Transformer 结构。使用流程为：安装 PyTorch 1.9、克隆仓库、用 notebook 准备 tri-spectral 数据集、下载 ImageNet 预训练模型、编译安装 SSN 超像素模块（或用内置 PyTorch 版本），随后以 torch.distributed.launch 进行训练与 GPU 测试，示例覆盖 WHU-Hi-LongKou 场景及 soft voting。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DCN-T 论文的官方 PyTorch 实现（ImageNet 预训练 + Transformer）
- 提供训练与 GPU 测试脚本，支持分布式启动（torch.distributed.launch）
- 超像素聚类支持编译安装 SSN 或使用内置 PyTorch 版本

## 适用场景

- 复现 TIP 2023 论文 DCN-T 的高光谱图像分类结果
- 在 WHU-Hi 等高光谱场景数据集上训练和测试分类模型
- 研究 Transformer 与双上下文机制在遥感图像分类中的应用

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5: ### Pytorch implementation of our paper for ImageNet Pretraining and Transformer-based image-level hyperspectral ima
> L24: 1. Install Pytorch 1.9 with Python 3.8.

## 星数曲线

```mermaid
xychart-beta
    title "DotWang/DCN-T 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-12-23 47 → 2026-12-29 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6b6001f96f04` · [字段定义](../../DATASET.md)*
