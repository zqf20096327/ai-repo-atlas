# open-edge-platform/geti

⭐ 1,396 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/open-edge-platform/geti) · [官网](https://docs.geti.intel.com) · 组织维护

**面向开发者的本地计算机视觉模型全生命周期平台**

Geti 是开源的端到端计算机视觉平台，覆盖标注、微调、优化、部署与推理，提供检测、分类、实例分割三类任务共 1,600+ 模型变体，经 OpenVINO 优化面向 Intel CPU/GPU/NPU，亦支持 NVIDIA CUDA。两种使用路径：Windows 应用（MSIX）/Docker 镜像的无代码界面，以及 PyPI 上的 getitune Python 库。支持从 10-20 张图片起步的交互式训练循环、INT8 量化、管道化实时视频推理，模型与数据集以 COCO/VOC/YOLO 等格式导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测、分类、实例分割 1,600+ 模型变体（含 RF-DETR、DINOv3 DETR、YOLO 系列及 timm 1600+ backbones）
- 无代码 Windows 应用/Docker 与 getitune Python 库双路径
- OpenVINO 导出与 INT8 量化，支持 Intel XPU 与 CUDA 加速
- 智能标注（含 Segment Anything 模型）与管道化实时视频推理（MQTT/webhook 汇）

## 适用场景

- 从少量图片起步训练目标检测模型并部署到边缘设备
- 通过无代码界面完成标注、训练与推理的迭代循环
- 在视频流上搭建源-模型-汇的实时预测管道
- 对模型做 INT8 量化以在资源受限设备上降低延迟

## 场景标签

`目标检测` `微调` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L14: **_Geti™_** is an open-source, end-to-end platform for building and continuously improving your own computer vision
> L180: Geti™ enables users to start building deep-learning computer vision models with as few as 10-20 images and take th

## 星数曲线

```mermaid
xychart-beta
    title "open-edge-platform/geti 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1378 --> 1397
    line [1379, 1380, 1381, 1384, 1385, 1387, 1388, 1390, 1391, 1394, 1395, 1396, 1396]
```

2026-11-25 1,379 → 2026-12-24 1,396（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7fb905bc1b03` · [字段定义](../../DATASET.md)*
