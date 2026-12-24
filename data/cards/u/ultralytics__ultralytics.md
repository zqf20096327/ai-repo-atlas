# ultralytics/ultralytics

⭐ 64,496 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ultralytics/ultralytics) · [官网](https://platform.ultralytics.com) · 组织维护

**YOLO 系列视觉模型库：检测/分割/姿态/跟踪一站式训练与推理**

Ultralytics 的 YOLO 模型 Python 包，支持目标检测、实例/语义分割、深度估计、图像分类、姿态估计、旋转框检测与视频目标跟踪等任务，各任务模型分别在 COCO、Cityscapes、ImageNet、DOTAv1 等数据集上预训练，首次使用自动下载权重。提供 CLI（yolo 命令）与 Python API 两种使用方式，覆盖训练、验证、预测与部署。安装要求 Python>=3.8 与 PyTorch>=1.8，另提供 Conda、Docker 与源码安装方式；商业使用需申请企业许可。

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

- 一个包覆盖 7 类视觉任务（检测/分割/深度/分类/姿态/OBB/跟踪）
- CLI 与 Python API 两种调用方式，预训练权重自动下载
- 各任务均有 n/s/m/l/x 五档模型及公开基准数据
- 支持 Conda/Docker/Git 源码等多种安装途径

## 适用场景

- 在图像和视频上做目标检测、分割与目标跟踪
- 训练自定义数据集的检测或姿态估计模型
- 部署轻量级检测模型到边缘设备
- 做旋转框检测（遥感等 DOTA 类任务）

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in co
> L91: Ultralytics supports a wide range of YOLO models, from early versions like YOLOv3 to the latest YOLO26. The tables 
> L65: You can use Ultralytics YOLO directly from the Command Line Interface (CLI) with the `yolo` command:

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/ultralytics 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 63607 --> 64576
    line [63687, 63749, 63782, 63815, 63821, 63847, 63889, 63924, 63976, 64005, 64026, 64039, 64075, 64148, 64181, 64203, 64217, 64233, 64274, 64284, 64338, 64358, 64380, 64396, 64432, 64475, 64496]
```

2026-11-25 63,687 → 2026-12-24 64,496（+809）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99500c1919bd` · [字段定义](../../DATASET.md)*
