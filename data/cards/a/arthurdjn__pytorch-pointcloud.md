# arthurdjn/pytorch-pointcloud

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/arthurdjn/pytorch-pointcloud) · [官网](https://pytorch-pointcloud.org) · 个人维护

**点云深度学习 PyTorch 模型库，含预训练权重**

以 timm/PyG 风格组织的点云深度学习库：提供 PointNet++、KPConv、RandLA-Net、VoteNet、SPVCNN、3DETR、PointTransformer、OctFormer、PointMamba 等模型的实现、预训练权重、数据集变换与推理接口，覆盖分类、部件分割、室内分割检测、LiDAR 分割检测等任务。检查点附带模型信息（transform、metrics、license）。部分模型需 CUDA 扩展（spconv、flash-attn）。项目处于 alpha 阶段，README 声明可能有破坏性变更。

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

- 提供多种点云架构的预训练权重与统一 create_model 接口
- 检查点附带 transform、metrics、license 等元信息
- 覆盖分类、分割、检测等点云任务
- 提供模型 zoo、文档与教程链接

## 适用场景

- 加载预训练点云模型对自己的数据做语义分割推理
- 在统一接口下跨架构做基准对比
- 复用点云骨干网络搭建自己的模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Deep learning on point clouds, with PyTorch.
> L4:  Models, pretrained weights, datasets, transforms and inferers, in the style of
> L60: model, info = tp.create_model("randlanet.semantickitti.tsung-han-wu", task="semantic-segmentation", pretrained=True

## 星数曲线

```mermaid
xychart-beta
    title "arthurdjn/pytorch-pointcloud 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-12-04 36 → 2027-01-02 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9920c4315f72` · [字段定义](../../DATASET.md)*
