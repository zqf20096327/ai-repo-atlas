# ultralytics/yolov3

⭐ 10,658 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ultralytics/yolov3) · [官网](https://docs.ultralytics.com/models/yolov3/) · 组织维护 · 中文 README

**YOLOv3 系列的 PyTorch 实现：训练、验证、推理与多格式导出**

Ultralytics 维护的 YOLOv3 PyTorch 实现，包含 YOLOv3、YOLOv3-SPP、YOLOv3-tiny 三个模型，提供 train.py、val.py、detect.py、export.py 完成训练、验证、推理与导出（TorchScript/ONNX/OpenVINO/TensorRT/CoreML/PaddlePaddle）。三个模型均在 COCO（80 类）上预训练，首次使用自动下载权重。架构由 models/*.yaml 声明式定义，可经 PyTorch Hub 加载。支持 Ultralytics Platform、Weights & Biases、Comet 等训练日志集成。采用 AGPL-3.0 与 Enterprise License 双许可，商用需申请企业许可。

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

## 能力要点

- 三个 COCO 预训练模型变体，首次使用自动下载权重
- 支持多格式导出：ONNX、TensorRT、CoreML、OpenVINO 等
- 架构以 YAML 声明式定义，无需写 Python 即可修改
- detect.py 支持摄像头、图片、视频等多种输入源

## 适用场景

- 在自己的数据集上训练目标检测模型
- 用预训练权重做图片/视频/摄像头实时检测
- 将模型导出为 ONNX/TensorRT 等格式部署到边缘设备

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv3 is a PyTorch implementation of the YOLOv3 (You Only Look Once, version 3) real-time object detec
> L84: Validate accuracy with `python val.py --weights yolov3.pt --data coco.yaml`, and export to other formats (TorchScri
> L109: The repository ships three variants of this architecture:

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov3 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10641 --> 10661
    line [10642, 10645, 10646, 10647, 10648, 10649, 10650, 10649, 10648, 10654, 10653, 10654, 10655, 10657, 10658, 10659, 10660, 10660]
```

2026-11-18 10,642 → 2026-12-17 10,660（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3e5481c9570d` · [字段定义](../../DATASET.md)*
