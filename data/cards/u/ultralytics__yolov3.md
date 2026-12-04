# ultralytics/yolov3

⭐ 10,653 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ultralytics/yolov3) · [官网](https://docs.ultralytics.com/models/yolov3/) · 组织维护 · 中文 README

**面向实时目标检测用户的 PyTorch 版 YOLOv3 训练推理库**

以 PyTorch 实现 YOLOv3、YOLOv3-SPP 与 YOLOv3-tiny 三个检测模型，提供训练、验证、推理与多格式导出工具，复用 ultralytics 包的共享工具。模型按 models/*.yaml 声明式定义，三个预训练权重（COCO 80 类）首次使用时自动下载；detect.py 支持摄像头、图片、视频等输入源，export.py 可导出 TorchScript、ONNX、OpenVINO、TensorRT、CoreML、PaddlePaddle 格式。安装需 Python>=3.8、PyTorch>=1.8；许可为 AGPL-3.0，商用需 Enterprise License。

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

- 提供 YOLOv3/YOLOv3-SPP/YOLOv3-tiny 三种变体的训练、验证、推理与导出工具链
- COCO 80 类预训练权重首次使用自动下载，支持 PyTorch Hub 直接加载
- detect.py 支持摄像头、图片、视频等多源推理，结果存至 runs/detect
- 导出 TorchScript、ONNX、OpenVINO、TensorRT、CoreML、PaddlePaddle 格式

## 适用场景

- 在自己的数据集上训练 YOLOv3 检测模型
- 对图片、视频或摄像头画面做实时目标检测
- 将模型导出为 ONNX/TensorRT 等格式部署到边缘设备

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv3 is a PyTorch implementation of the YOLOv3 (You Only Look Once, version 3) real-time object detec
> L16: This repository packages the three classic YOLOv3 detection models — **YOLOv3**, **YOLOv3-SPP**, and **YOLOv3-tiny*

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov3 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 10620 --> 10657
    line [10630, 10631, 10623, 10632, 10637, 10638, 10639, 10642, 10645, 10646, 10647, 10648, 10649, 10650, 10649, 10648, 10654, 10653]
```

2026-11-01 10,630 → 2026-12-04 10,653（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a7b1efa5dd1e` · [字段定义](../../DATASET.md)*
