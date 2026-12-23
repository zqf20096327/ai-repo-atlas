# ultralytics/yolov5

⭐ 58,396 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ultralytics/yolov5) · [官网](https://docs.ultralytics.com/yolov5/) · 组织维护 · 中文 README

**为开发者提供 PyTorch 实现的目标检测/实例分割/分类模型**

Ultralytics 基于 PyTorch 的 YOLOv5 视觉模型库：提供目标检测、实例分割与图像分类的训练与推理。内置 detect.py 推理脚本（支持摄像头等来源）、train.py 训练脚本、PyTorch Hub 加载方式，COCO 预训练权重（n/s/m/l/x 及 P6、-seg 系列）自动下载；支持导出 ONNX、TensorRT、CoreML、TFLite 等部署格式，含多 GPU DDP 训练、TTA、模型剪枝等教程。Python>=3.8、PyTorch>=1.8 环境下 git clone 安装。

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

- 目标检测、实例分割、图像分类的训练与推理
- COCO 预训练权重（n/s/m/l/x、P6、-seg）自动下载
- 模型导出 TFLite/ONNX/CoreML/TensorRT 部署格式
- detect.py 支持摄像头等多种输入源，PyTorch Hub 集成

## 适用场景

- 在自己的数据集上训练目标检测模型
- 对图片或摄像头视频流做实时检测
- 将模型导出为 ONNX/TensorRT 部署到边缘设备

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv5 🚀 is a fast, accurate, and easy-to-use computer vision model developed by Ultralytics. Based on 
> L74: The `detect.py` script runs inference on various sources. It automatically downloads models from the latest YOLOv5 
> L102: - **Model Export (TFLite, ONNX, CoreML, TensorRT)** 🚀: Convert your models to various deployment formats like ONNX

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov5 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 58290 --> 58405
    line [58299, 58305, 58311, 58317, 58319, 58320, 58328, 58338, 58342, 58351, 58353, 58359, 58356, 58360, 58374, 58377, 58380, 58376, 58379, 58381, 58379, 58380, 58386, 58390, 58393, 58396]
```

2026-11-24 58,299 → 2026-12-23 58,396（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `62847735d462` · [字段定义](../../DATASET.md)*
