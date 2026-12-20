# roboflow/rf-detr

⭐ 10,372 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/roboflow/rf-detr) · [官网](https://rfdetr.roboflow.com) · 组织维护

**实时目标检测/分割模型，为微调设计**

Roboflow 开发的实时 transformer 架构，在统一 API 下支持目标检测、实例分割与关键点检测（预览），基于 DINOv2/PE-Core-T 主干，发布从 Atto 到 2XLarge 的多种模型尺寸，专为在自有数据集上微调而设计。通过 pip 安装 rfdetr 包使用，部分尺寸在可选 rfdetr[plus] 扩展中并采用 PML 1.0 许可（商业自托管需 Enterprise 附加项）。提供 COCO 与 RF100-VL 基准数据及 Inference 库运行方式。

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
- 多种模型尺寸（Atto 至 2XLarge），基于 DINOv2 / PE-Core-T 主干
- 核心包与多数模型尺寸采用 Apache 2.0 许可
- 支持通过 Inference 库运行模型

## 适用场景

- 在自定义数据集上微调实时目标检测模型
- 图像实例分割与关键点检测
- 自托管部署检测模型到商业产品

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L13: RF-DETR is a real-time transformer architecture for object detection, instance segmentation, and keypoint detection
> L15: RF-DETR supports object detection, instance segmentation, and keypoint detection (preview) in a single, consistent 

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/rf-detr 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 10093 --> 10397
    line [10118, 10123, 10129, 10147, 10165, 10176, 10187, 10190, 10194, 10202, 10214, 10224, 10237, 10247, 10252, 10266, 10283, 10297, 10308, 10314, 10321, 10333, 10344, 10365, 10371, 10372]
```

2026-11-21 10,118 → 2026-12-20 10,372（+254）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cd82c1bbbc40` · [字段定义](../../DATASET.md)*
