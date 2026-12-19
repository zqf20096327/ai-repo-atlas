# CVHub520/X-AnyLabeling

⭐ 11,182 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/CVHub520/X-AnyLabeling) · [官网](https://xanylabeling.com) · 个人维护 · 中文 README

**给视觉/多模态数据标注者的 AI 辅助跨平台标注工具**

X-AnyLabeling 是一款跨平台桌面应用，用于标注文本、图像、视频、点云和多模态数据。内置多类标注工具，集成 YOLO 系列、SAM 系列、Grounding DINO、OCR/文档解析等模型，提供 AI 辅助标注、自动标注与批量数据集预测；支持通过 ONNX Runtime、TensorRT、vLLM 等进行本地或远程推理，可导入导出 COCO、YOLO、VOC 等多种格式；另有 X-AnyLabeling-Server 作为远程推理后端。界面支持英/中/日/韩四种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 2D 分类、检测、分割、姿态、跟踪、OCR、文档解析与 3D 点云等标注任务
- 模型库集成 SAM 1/2/3、Grounding DINO、YOLO 全系、PP-OCR、VLM 等多类模型
- 支持本地与远程推理（ONNX Runtime/TensorRT/vLLM/SGLang）
- 支持 COCO/YOLO/VOC/DOTA 等多格式导入导出与自定义模型接入

## 适用场景

- 用 AI 辅助快速标注图像检测与分割数据集
- 对已有数据集做批量模型预标注
- 进行 3D 点云检测与分割标注
- 解析文档并标注 OCR 与关键信息

## 场景标签

`目标检测` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L36: **X-AnyLabeling** is a lightweight, efficient, and unified cross-platform desktop application for AI-assisted annot
> L43: * Integrates a wide range of state-of-the-art deep learning models for AI-assisted annotation, automated labeling, 
> L44: * Supports both local and remote inference through engines and serving frameworks such as `ONNX Runtime`, `TensorRT

## 星数曲线

```mermaid
xychart-beta
    title "CVHub520/X-AnyLabeling 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10977 --> 11199
    line [10995, 11000, 11004, 11011, 11015, 11029, 11039, 11048, 11053, 11055, 11068, 11085, 11091, 11098, 11104, 11109, 11120, 11135, 11146, 11148, 11151, 11152, 11160, 11165, 11178, 11181]
```

2026-11-20 10,995 → 2026-12-19 11,181（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6bd0d36a7199` · [字段定义](../../DATASET.md)*
