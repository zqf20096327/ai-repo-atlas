# roboflow/rf-detr

⭐ 10,422 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/roboflow/rf-detr) · [官网](https://rfdetr.roboflow.com) · 组织维护

**面向微调的实时目标检测与实例分割模型（Roboflow 开发）**

RF-DETR 是 Roboflow 开发的实时 transformer 模型架构，基于 DINOv2 视觉 backbone（小尺寸型号用 PE-Core-T），支持目标检测、实例分割与关键点检测（预览），在统一 API 下提供从 Atto 到 2XLarge 的多档模型尺寸。尺寸经神经架构搜索生成，面向需要在自定义数据集上微调的用户。通过 pip 安装 rfdetr 包运行，部分大尺寸型号需 rfdetr[plus] 扩展且受 PML 1.0 许可约束。附 COCO 与 RF100-VL 基准及与 YOLO 系列等模型的对比表。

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

- 单一 API 支持检测、实例分割与关键点检测（预览）
- 9 档检测尺寸与 6 档分割尺寸可选，经神经架构搜索生成
- rfdetr 包可直接推理，也可通过 Inference 库运行
- 提供 COCO 与 RF100-VL 基准数据及统一测量方法说明

## 适用场景

- 在自定义数据集上微调实时目标检测模型
- 图像实例分割任务
- 人体关键点/姿态检测（预览功能）
- 对比不同实时检测模型在 COCO 上的精度与延迟

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L13: RF-DETR is a real-time transformer architecture for object detection, instance segmentation, and keypoint detection
> L15: RF-DETR supports object detection, instance segmentation, and keypoint detection (preview) in a single, consistent 
> L25: To install RF-DETR, install the `rfdetr` package in a **Python>=3.11** environment with `pip`.

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/rf-detr 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10121 --> 10441
    line [10147, 10165, 10176, 10187, 10190, 10194, 10202, 10214, 10224, 10237, 10247, 10252, 10266, 10283, 10297, 10308, 10314, 10321, 10333, 10344, 10365, 10371, 10372, 10379, 10391, 10407, 10415]
```

2026-11-25 10,147 → 2026-12-24 10,415（+268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d571e4e7014` · [字段定义](../../DATASET.md)*
