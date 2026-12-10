# ultralytics/yolov5

⭐ 58,374 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/ultralytics/yolov5) · [官网](https://docs.ultralytics.com/yolov5/) · 组织维护 · 中文 README

**给视觉开发者提供目标检测/实例分割/分类模型的训练与推理工具**

基于 PyTorch 的计算机视觉模型库，支持目标检测、实例分割、图像分类任务的训练、验证、推理与导出。提供 detect.py/train.py/export.py 脚本与 PyTorch Hub 加载方式，模型与数据集自动下载，覆盖 n/s/m/l/x 五档预训练权重及 v7.0 引入的分割模型。安装要求 Python>=3.8 与 PyTorch>=1.8，导出支持 ONNX、CoreML、TensorRT、TFLite 等部署格式。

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

- 维护:`active` — 距上次 push 0.6 天,年发版 0,337 位贡献者
- 涨星:近 1 天 **-1**(自 20261016 起算)
- 安装:pypi 包 `ultralytics` 月下载 4,182,818

## 能力要点

- 目标检测、实例分割、图像分类三任务，含训练/验证/推理脚本
- 支持多 GPU 分布式训练与 AutoBatch
- 导出为 ONNX、TensorRT、CoreML、TFLite 等部署格式
- PyTorch Hub 加载，模型与数据集自动下载

## 适用场景

- 在自定义数据集上训练目标检测模型
- 用 detect.py 对图片/摄像头/视频做推理检测
- 将训练好的模型导出为 TensorRT 部署到 Jetson 设备
- 对分割数据集训练实例分割模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv5 🚀 is a fast, accurate, and easy-to-use computer vision model developed by Ultralytics. Based on 
> L85: The commands below demonstrate how to reproduce YOLOv5 COCO dataset results. Both models and datasets are downloade
> L102: - **Model Export (TFLite, ONNX, CoreML, TensorRT)** 🚀: Convert your models to various deployment formats like ONNX

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov5 星数(近 25 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 58249 --> 58385
    line [58260, 58262, 58265, 58267, 58272, 58280, 58285, 58289, 58288, 58290, 58299, 58305, 58311, 58317, 58319, 58320, 58328, 58338, 58342, 58351, 58353, 58359, 58356, 58360, 58374]
```

2026-11-11 58,260 → 2026-12-10 58,374（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `6f177b501486` · [字段定义](../../DATASET.md)*
