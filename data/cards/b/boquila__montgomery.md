# boquila/montgomery

⭐ 17 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/boquila/montgomery) · [官网](https://boquila.org/montgomery) · 个人维护

**Rust 计算机视觉训练与推理 CLI：GPU 上训练检测分割模型**

Rust 库与 CLI，基于 Burn 提供 CPU/GPU 上的计算机视觉推理与 WGPU 训练。任务覆盖目标检测、实例分割、语义分割、深度估计与图像分类；支持 YOLOX/YOLOv8/YOLO11/YOLO26/DINOv3/EfficientNetV2 等模型。训练带验证、可恢复 checkpoint 与 Burnpack/ONNX 导出；另提供数据集检查/转换/缩放、无数据分类器蒸馏、基准测试等命令。普通推理无需 Python、PyTorch 或 ONNX Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WGPU 训练，支持验证、可恢复 checkpoint 与 Burnpack/ONNX 导出
- 覆盖检测、实例分割、语义分割、深度估计与分类五类任务
- 普通推理无需 Python、PyTorch 或 ONNX Runtime
- 提供数据集准备、无数据蒸馏与基准测试工具链

## 适用场景

- 在 GPU 上从零训练或微调 YOLO 系列检测/分割模型
- 用 CLI 对图片做检测分割与深度估计推理
- 将训练好的模型导出为 ONNX 供其他环境使用

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: Native object detection, instance segmentation, semantic segmentation, depth estimation, and image classification in
> L10: Montgomery is a Rust library and CLI for computer vision.
> L14: - Detection, instance segmentation, semantic segmentation, depth estimation, and classification

## 星数曲线

```mermaid
xychart-beta
    title "boquila/montgomery 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0787a4d8f202` · [字段定义](../../DATASET.md)*
