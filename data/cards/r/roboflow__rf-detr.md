# roboflow/rf-detr

⭐ 10,344 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/roboflow/rf-detr) · [官网](https://rfdetr.roboflow.com) · 组织维护

**实时目标检测/分割/关键点模型架构，面向微调场景**

Roboflow 开发的实时 transformer 检测架构，基于 DINOv2 视觉骨干（部分小尺寸使用 PE-Core-T），通过单一 API 提供目标检测、实例分割与关键点检测（预览）。模型尺寸从 Atto 到 2XLarge，部分由神经架构搜索生成，并可在 Roboflow 平台上用自己的数据集训练 NAS。核心包与多数尺寸按 Apache 2.0 发布；Atto/Femto/Pico/XL/2XL 位于可选 `rfdetr[plus]` 扩展，按 PML 1.0 许可，商业自托管需 Enterprise 附加项。安装通过 pip，Python>=3.10，也可从源码安装开发分支。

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

- 单一 API 覆盖目标检测、实例分割与关键点检测（预览）
- 模型尺寸从 Atto 到 2XLarge，含 NAS 生成的发布尺寸
- 基准在 COCO 与 RF100-VL 上报告，延迟基于 NVIDIA T4/TensorRT/FP16 测量
- 可通过 Inference 库或 supervision 配合运行

## 适用场景

- 在自定义数据集上微调实时目标检测模型
- 需要实例分割或关键点检测的视觉任务
- 在 COCO 预训练权重上直接推理并获取类别名

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L13: RF-DETR is a real-time transformer architecture for object detection, instance segmentation, and keypoint detection
> L15: RF-DETR supports object detection, instance segmentation, and keypoint detection (preview) in a single, consistent 
> L17: **Commercially usable under Apache 2.0.** The `rfdetr` package, RF-DETR Nano, Small, Medium and Large detection, ev

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/rf-detr 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10067 --> 10369
    line [10092, 10106, 10111, 10118, 10123, 10129, 10147, 10165, 10176, 10187, 10190, 10194, 10202, 10214, 10224, 10237, 10247, 10252, 10266, 10283, 10297, 10308, 10314, 10321, 10333, 10344]
```

2026-11-18 10,092 → 2026-12-17 10,344（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d77932bab785` · [字段定义](../../DATASET.md)*
