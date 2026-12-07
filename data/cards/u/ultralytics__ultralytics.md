# ultralytics/ultralytics

⭐ 64,039 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ultralytics/ultralytics) · [官网](https://platform.ultralytics.com) · 组织维护 · 中文 README

**给开发者的 YOLO 系列视觉模型库：检测/分割/姿态/跟踪**

Ultralytics 维护的 YOLO 系列模型实现，覆盖目标检测、实例分割、语义分割、深度估计、图像分类、姿态估计、旋转框检测与跨帧跟踪任务。提供 CLI（yolo 命令）与 Python API 两种调用方式，预训练权重首次使用时自动下载；各任务模型分别在 COCO、Cityscapes、ImageNet、DOTAv1 等数据集上预训练，README 附各档模型在 CPU ONNX 与 T4 TensorRT 上的速度与精度表。安装要求 Python>=3.8 与 PyTorch>=1.8，商业使用需另行申请企业许可。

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

- CLI 与 Python API 两种调用方式，预训练权重自动下载
- 支持检测、分割、语义分割、深度估计、分类、姿态、OBB 与跟踪任务
- 提供 Conda、Docker、源码等多种安装途径
- 附各任务模型在 COCO/Cityscapes/ImageNet/DOTAv1 的精度与速度指标表

## 适用场景

- 在图片和视频上运行目标检测与目标跟踪
- 对图像做实例分割、语义分割或旋转框检测
- 训练与部署姿态估计或图像分类模型
- 用深度估计模型生成逐像素深度图

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in co
> L65: You can use Ultralytics YOLO directly from the Command Line Interface (CLI) with the `yolo` command:
> L79: from ultralytics import YOLO

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/ultralytics 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 62683 --> 64162
    line [62806, 63220, 63284, 63301, 63328, 63356, 63407, 63457, 63494, 63537, 63563, 63606, 63630, 63644, 63669, 63687, 63749, 63782, 63815, 63821, 63847, 63889, 63924, 63976, 64005, 64026, 64039]
```

2026-11-07 62,806 → 2026-12-07 64,039（+1,233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d405fe1f8181` · [字段定义](../../DATASET.md)*
