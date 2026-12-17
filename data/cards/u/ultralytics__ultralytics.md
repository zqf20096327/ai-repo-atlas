# ultralytics/ultralytics

⭐ 64,284 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ultralytics/ultralytics) · [官网](https://platform.ultralytics.com) · 组织维护 · 中文 README

**为开发者提供 YOLO 系列模型的检测、分割、分类、姿态估计与跟踪工具包**

Ultralytics 的官方 Python 包，集成 YOLOv3 至 YOLO26 等多代模型，覆盖目标检测、实例分割、语义分割、深度估计、图像分类、姿态估计、旋转框检测与多目标跟踪任务。提供 CLI（yolo 命令）与 Python API 两种调用方式，预训练模型首次使用时自动从官方 release 下载。支持训练、验证、预测与部署流程，README 附各任务在 COCO/Cityscapes/ImageNet/NYU Depth V2/DOTAv1 等数据集上的模型规格与指标表。商业使用需申请企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,467 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `ultralytics` 月下载 4,182,818

## 能力要点

- 支持检测、分割、深度估计、分类、姿态、OBB、跟踪等多任务模型
- 提供 yolo CLI 与 from ultralytics import YOLO 的 Python API
- 预训练模型在首次使用时自动下载（L91）
- 支持 pip/Conda/Docker/源码等多种安装方式

## 适用场景

- 在图像和视频中检测并跟踪目标
- 对图像做实例分割或语义分割
- 用预训练模型做人像关键点/姿态估计
- 在自定义数据集上训练 YOLO 模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in co
> L54: pip install ultralytics
> L79: from ultralytics import YOLO

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/ultralytics 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 63463 --> 64358
    line [63537, 63563, 63606, 63630, 63644, 63669, 63687, 63749, 63782, 63815, 63821, 63847, 63889, 63924, 63976, 64005, 64026, 64039, 64075, 64148, 64181, 64203, 64217, 64233, 64274, 64284]
```

2026-11-18 63,537 → 2026-12-17 64,284（+747）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `de710130caeb` · [字段定义](../../DATASET.md)*
