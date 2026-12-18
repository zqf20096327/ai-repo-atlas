# ultralytics/yolov8

⭐ 89 · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ultralytics/yolov8) · [官网](https://platform.ultralytics.com/ultralytics/yolov8) · 组织维护

**面向视觉任务用户的 YOLOv8 快速入门与发现页**

该仓库是 YOLOv8 的轻量发现页，规范实现维护于 ultralytics/ultralytics。YOLOv8 通过 ultralytics Python 包提供目标检测、实例分割、图像分类、姿态估计、旋转框检测与跟踪六类任务，支持 Python 与 CLI 两种工作流，模型权重在首次使用时自动从 Ultralytics assets 发布版下载。README 给出 pip 安装、CLI 与 Python 用法示例、模型列表及 TensorRT/ONNX/CoreML/TFLite 导出格式说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类视觉任务：检测、实例分割、分类、姿态估计、旋转框检测、跟踪
- Python 与 CLI 双工作流，CLI 单命令即可预测
- 提供 n/s/m/l/x 五档模型权重，训练/验证/预测/导出全支持
- 支持导出到 TensorRT、ONNX、CoreML、TFLite 等格式

## 适用场景

- 对图像做目标检测或实例分割
- 训练自定义检测/分类/姿态模型并导出部署格式
- 在边缘设备上运行视觉模型推理

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L17: through the official Ultralytics YOLO package. It supports object
> L21: This repository is a lightweight discovery page for YOLOv8. The canonical implementation, package releases, model
> L75: YOLOv8 models are available for detection, segmentation, classification, pose estimation, and oriented object detec

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolov8 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 70 --> 90
    line [71, 72, 73, 74, 75, 78, 81, 86, 87, 88, 89]
```

2026-11-19 71 → 2026-12-18 89（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5ceaf505e0cd` · [字段定义](../../DATASET.md)*
