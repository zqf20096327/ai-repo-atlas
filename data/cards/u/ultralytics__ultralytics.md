# ultralytics/ultralytics

⭐ 64,651 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ultralytics/ultralytics) · [官网](https://platform.ultralytics.com) · 组织维护

**面向开发者的 YOLO 系列视觉模型库，覆盖检测、分割、姿态等任务**

Ultralytics 维护的 YOLO 模型库，提供目标检测、实例/语义分割、深度估计、图像分类、姿态估计、目标跟踪与旋转框检测任务，模型在 COCO、Cityscapes、ImageNet、DOTAv1 等数据集上预训练，首次使用自动下载权重。通过 pip 安装，提供 CLI（yolo 命令）与 Python API 两种调用方式，支持训练、验证、预测与部署，另有 Conda、Docker 与 Git 源码安装途径；商业使用需申请企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,467 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `ultralytics` 月下载 4,182,818

## 能力要点

- 覆盖检测、分割、深度、分类、姿态、OBB 等多任务的预训练模型（YOLOv3 至 YOLO26）
- CLI 与 Python API 两种调用方式，配置参数一致
- 跟踪模式兼容 Detection/Segmentation/Pose/OBB 模型
- 提供 Colab/Kaggle/Binder 在线环境入口

## 适用场景

- 在图像或视频上运行目标检测与实例分割
- 在自己的数据集上训练并验证 YOLO 模型
- 行人姿态估计与视频帧间目标跟踪
- 遥感图像旋转框检测（DOTAv1 预训练）

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in co
> L65: You can use Ultralytics YOLO directly from the Command Line Interface (CLI) with the `yolo` command:
> L91: Ultralytics supports a wide range of YOLO models, from early versions like YOLOv3 to the latest YOLO26. The tables 

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/ultralytics 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 63767 --> 64731
    line [63847, 63889, 63924, 63976, 64005, 64026, 64039, 64075, 64148, 64181, 64203, 64217, 64233, 64274, 64284, 64338, 64358, 64380, 64396, 64432, 64475, 64496, 64528, 64543, 64556, 64571, 64651]
```

2026-12-01 63,847 → 2026-12-31 64,651（+804）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7675bdc9abf4` · [字段定义](../../DATASET.md)*
