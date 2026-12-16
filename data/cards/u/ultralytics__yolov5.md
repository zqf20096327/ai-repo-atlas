# ultralytics/yolov5

⭐ 58,381 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/yolov5) · [官网](https://docs.ultralytics.com/yolov5/) · 组织维护 · 中文 README

**基于 PyTorch 的目标检测/分割/分类模型库**

Ultralytics 提供的计算机视觉模型仓库，基于 PyTorch 实现，支持目标检测、实例分割与图像分类任务。提供 detect.py/train.py 脚本、PyTorch Hub 推理接口、COCO 预训练权重（n/s/m/l/x 多规格）与导出功能（ONNX、TensorRT、TFLite、CoreML）。安装需 Python>=3.8 与 PyTorch>=1.8，通过 git clone 获取。README 另提示新版 ultralytics 包含更多任务与统一接口。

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

- 提供 10 种 COCO 预训练检测权重（n 到 x6）及 5 种分割权重
- detect.py 支持摄像头等多种输入源，模型自动下载
- export.py 导出 ONNX FP32 / TensorRT FP16 等部署格式
- 支持多 GPU 训练、AutoBatch、TTA、模型剪枝与集成

## 适用场景

- 在自己的数据集上训练目标检测或实例分割模型
- 用 detect.py 对图像或视频流做检测推理
- 将训练好的模型导出为 ONNX/TensorRT 用于部署
- 在 NVIDIA Jetson 设备上部署检测模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv5 🚀 is a fast, accurate, and easy-to-use computer vision model developed by Ultralytics. Based on 
> L85: The commands below demonstrate how to reproduce YOLOv5 COCO dataset results. Both models and datasets are downloade

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov5 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 58270 --> 58391
    line [58280, 58285, 58289, 58288, 58290, 58299, 58305, 58311, 58317, 58319, 58320, 58328, 58338, 58342, 58351, 58353, 58359, 58356, 58360, 58374, 58377, 58380, 58376, 58379, 58381]
```

2026-11-17 58,280 → 2026-12-16 58,381（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `cc45405418ec` · [字段定义](../../DATASET.md)*
