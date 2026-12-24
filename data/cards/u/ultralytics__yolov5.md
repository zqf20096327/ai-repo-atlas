# ultralytics/yolov5

⭐ 58,398 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ultralytics/yolov5) · [官网](https://docs.ultralytics.com/yolov5/) · 组织维护 · 中文 README

**面向视觉任务开发者的目标检测/分割/分类 PyTorch 模型库**

Ultralytics 基于 PyTorch 的 YOLOv5 模型实现，覆盖目标检测、实例分割与图像分类的训练、验证、推理与导出（ONNX/TensorRT/TFLite/CoreML）。提供预训练权重（n/s/m/l/x 及 P6 版本）、PyTorch Hub 加载、detect.py/train.py 脚本与多 GPU DDP 训练；模型与数据集自动下载。README 另引导使用统一接口的 ultralytics 包以获取更新架构。企业许可需单独申请。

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

- 提供 YOLOv5n/s/m/l/x 及 P6 预训练权重，含 COCO mAP 与延迟指标表
- 支持检测、实例分割、分类的训练与推理，模型/数据集自动下载
- 支持导出 ONNX、TensorRT、TFLite、CoreML 部署格式
- 集成 Weights & Biases、ClearML、Comet、Roboflow、OpenVINO 等工具链

## 适用场景

- 在自己的数据集上训练目标检测模型
- 用预训练权重对图片/摄像头画面做检测推理
- 将模型导出为 TensorRT/ONNX 部署到 Jetson 等设备
- 训练实例分割模型并验证 mask 精度

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv5 🚀 is a fast, accurate, and easy-to-use computer vision model developed by Ultralytics. Based on 
> L74: The `detect.py` script runs inference on various sources. It automatically downloads models from the latest YOLOv5 
> L83:  Training

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov5 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 58296 --> 58408
    line [58305, 58311, 58317, 58319, 58320, 58328, 58338, 58342, 58351, 58353, 58359, 58356, 58360, 58374, 58377, 58380, 58376, 58379, 58381, 58379, 58380, 58386, 58390, 58393, 58396, 58399]
```

2026-11-25 58,305 → 2026-12-24 58,399（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `02dfa3e8a9e8` · [字段定义](../../DATASET.md)*
