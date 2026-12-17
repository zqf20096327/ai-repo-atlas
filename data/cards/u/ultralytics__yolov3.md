# ultralytics/yolov3

⭐ 10,660 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/yolov3) · [官网](https://docs.ultralytics.com/models/yolov3/) · 组织维护 · 中文 README

**YOLOv3 系列实时目标检测模型的 PyTorch 实现**

打包 YOLOv3、YOLOv3-SPP、YOLOv3-tiny 三个检测模型，提供训练（train.py）、验证（val.py）、推理（detect.py/PyTorch Hub）与多格式导出（export.py）工具链。模型在 COCO 80 类上预训练，首次使用自动下载权重；架构通过 YAML 声明式定义，可检查和修改。复用 ultralytics 包的共享工具，支持多 GPU 训练、TTA、模型集成与超参调优。AGPL-3.0 开源，商业使用需购买企业许可。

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

- 提供训练、验证、推理、导出完整工具链
- 三种预训练权重（COCO 80 类）自动下载
- 架构以 models/*.yaml 声明式定义，无需写 Python 即可修改
- 支持导出 TorchScript/ONNX/OpenVINO/TensorRT/CoreML/PaddlePaddle

## 适用场景

- 在自己的数据集上训练定制目标检测模型
- 对图像、视频或摄像头流做实时目标检测
- 将模型导出为 ONNX/TensorRT 等格式部署到边缘设备

## 场景标签

`目标检测` `模型训练` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L14: Ultralytics YOLOv3 is a PyTorch implementation of the YOLOv3 (You Only Look Once, version 3) real-time object detec
> L16: This repository packages the three classic YOLOv3 detection models — **YOLOv3**, **YOLOv3-SPP**, and **YOLOv3-tiny*
> L113: - **YOLOv3-tiny** — a compact backbone with detection at two scales, optimized for CPU and edge devices where spee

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `8020f17880f3` · [字段定义](../../DATASET.md)*
