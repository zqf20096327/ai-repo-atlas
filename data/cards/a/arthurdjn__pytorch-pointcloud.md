# arthurdjn/pytorch-pointcloud

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/arthurdjn/pytorch-pointcloud) · [官网](https://pytorch-pointcloud.org) · 个人维护

**点云深度学习 PyTorch 模型库：预训练权重+统一接口**

以 timm/PyG 风格组织的点云深度学习库，收录 PointNet++、KPConv、RandLA-Net、VoteNet、SPVCNN、3DETR、PointTransformer、OctFormer、PointMamba 等模型，提供预训练权重、数据集、变换与推理接口；checkpoint 内含模型变换、指标与许可信息，可用 return_info 读取并套用到自有数据。覆盖分类、部件分割、室内检测分割、LiDAR 分割检测等任务，附带示例与训练配方。当前处于 alpha 阶段，接口可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 收录 PointNet++/KPConv/RandLA-Net/SPVCNN/3DETR/OctFormer/PointMamba 等多个点云模型的预训练权重
- 统一接口 create_model 加载模型并返回 transform、metrics、license 等 checkpoint 信息
- 变换可通过 allow_missing_keys 跳过缺失键，适配自有数据
- Apache 2.0 许可，提供 PyPI 安装与文档

## 适用场景

- 加载预训练点云模型做语义分割或目标检测推理
- 在统一接口下跨架构做点云基准比较
- 将点云 backbone/layer 复用到自己的项目

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Deep learning on point clouds, with PyTorch.
> L70: `torch-pointcloud` is a library of pretrained models that makes common layers and backbones easy to reuse. It does

## 星数曲线

```mermaid
xychart-beta
    title "arthurdjn/pytorch-pointcloud 星数(近 5 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-20", "2026-12-12", "2026-12-14"]
    y-axis "stars" 32 --> 38
    line [33, 34, 36, 37, 37]
```

2026-11-15 33 → 2026-12-14 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fb607102f9b3` · [字段定义](../../DATASET.md)*
