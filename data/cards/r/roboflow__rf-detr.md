# roboflow/rf-detr

⭐ 10,266 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/roboflow/rf-detr) · [官网](https://rfdetr.roboflow.com) · 组织维护

**面向开发者的实时目标检测/分割模型，支持微调**

Roboflow 开发的实时 transformer 模型架构，支持目标检测、实例分割与关键点检测（预览），基于 DINOv2 视觉 backbone（Atto/Femto/Pico 使用 PE-Core-T），通过 pip 以 rfdetr 包发布。提供 Nano 到 2XLarge 多种尺寸与统一 API，针对 COCO 与 RF100-VL 在 NVIDIA T4（TensorRT, FP16, batch=1）上报告精度与延迟基准。多数尺寸按 Apache 2.0 许可发布，Atto/Femto/Pico/XL/2XL 在可选的 rfdetr[plus] 扩展包中按 Roboflow PML 1.0 发布。也可通过 Inference 库运行，配套 HF Space、cookbooks 与 Discord。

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

- 单一 API 支持检测、实例分割与关键点检测三种任务
- Nano 至 2XLarge 多种模型尺寸，附 COCO/RF100-VL 基准表
- 核心尺寸按 Apache 2.0 许可，声明可商用；部分尺寸在 rfdetr[plus] 下按 PML 1.0 发布
- 基于 DINOv2/PE-Core-T backbone，尺寸由神经架构搜索（NAS）生成

## 适用场景

- 在自定义数据集上微调实时目标检测模型
- 部署实例分割或关键点检测推理
- 按精度-延迟需求选择不同模型尺寸进行部署

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L13: RF-DETR is a real-time transformer architecture for object detection, instance segmentation, and keypoint detection
> L15: RF-DETR supports object detection, instance segmentation, and keypoint detection (preview) in a single, consistent 

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/rf-detr 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9982 --> 10276
    line [10006, 10034, 10043, 10053, 10061, 10064, 10070, 10080, 10092, 10106, 10111, 10118, 10123, 10129, 10147, 10165, 10176, 10187, 10190, 10194, 10202, 10214, 10224, 10237, 10247, 10252, 10252]
```

2026-11-08 10,006 → 2026-12-08 10,252（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7b29c7158491` · [字段定义](../../DATASET.md)*
