# open-mmlab/mmpose

⭐ 8,167 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/open-mmlab/mmpose) · [官网](https://mmpose.readthedocs.io/en/latest/) · 组织维护 · 中文 README

**基于 PyTorch 的开源姿态估计工具箱与基准**

MMPose 是 OpenMMLab 项目下的姿态估计开源工具箱，基于 PyTorch（主分支要求 PyTorch 1.8+），覆盖 2D 多人人体姿态估计、手部/面部关键点检测、全身 133 关键点、3D 人体网格恢复、服饰关键点与动物姿态等任务。内置多种自顶向下与自底向上算法实现（DeepPose、HRNet、SimCC 等 20+ 种），直接支持 COCO、MPII、CrowdPose 等数十个数据集，提供 Model Zoo 预训练模型、模块化组件组合、API 文档与部署教程，面向研究者复现方法与开发者构建姿态估计应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 2D/3D 人体、手部、面部、动物等多类姿态分析任务
- 收录 20+ 种算法实现与 20+ 种 backbone（ResNet、Swin、PVT 等）
- 直接支持 COCO、MPII、CrowdPose 等 30+ 数据集
- 提供 Model Zoo、模块化组件组合与部署教程

## 适用场景

- 为人体/动物姿态估计研究复现基线并训练新模型
- 检测图像中的手部或面部关键点
- 在自定义数据集上训练姿态估计模型并部署

## 场景标签

`模型评测` `模型训练` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L57: MMPose is an open-source toolbox for pose estimation based on PyTorch.
> L68:  We support a wide spectrum of mainstream pose analysis tasks in current research community, including 2d multi-per
> L73:  MMPose implements multiple state-of-the-art (SOTA) deep learning models, including both top-down & bottom-up appro

## 星数曲线

```mermaid
xychart-beta
    title "open-mmlab/mmpose 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8134 --> 8170
    line [8137, 8139, 8140, 8144, 8158, 8166, 8167, 8167]
```

2026-12-23 8,137 → 2027-01-02 8,167（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1a2a1bff51f5` · [字段定义](../../DATASET.md)*
