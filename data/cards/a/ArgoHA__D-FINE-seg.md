# ArgoHA/D-FINE-seg

⭐ 253 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 组织维护

**给视觉开发者的一体化实时检测/分割/关键点训练部署框架**

基于 D-FINE 论文构建的 PyTorch 框架，通过一个 task 配置项支持目标检测、实例分割、语义分割与关键点估计四种任务，提供 N 到 X 五种规模及对应预训练权重。工作流覆盖数据准备（YOLO/COCO JSON/PNG mask 标注）、DDP 训练、导出（ONNX/TensorRT/OpenVINO/CoreML）与多后端推理，附带 C++ 核心库、ROS 2 节点、ByteTrack 跟踪与 SAM3 自动标注。注意：从 Cityscapes 权重微调的模型继承其非商业条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一代码库经 task 配置项切换检测/实例分割/语义分割/关键点四种任务
- 预训练权重首次使用时自动从 Hugging Face 下载
- C++ 核心库仅依赖 CUDA 与 TensorRT，面向机器人与 Jetson 嵌入部署
- 支持 RGB+热成像/深度等多通道 .npy 输入训练

## 适用场景

- 训练自己的检测、分割或姿态估计数据集并导出部署
- 在 Jetson 等边缘设备上做低延迟实时推理
- 用 SAM3 对原始图像做自动标注再训练
- 通过 ROS 2 节点接入机器人相机流水线

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Real-Time Object Detection, Keypoint Estimation, Instance and Semantic Segmentation
> L21: D-FINE-seg is an **Apache-2.0 alternative to Ultralytics YOLO**: a framework for real-time **object detection**, **

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 246 --> 254
    line [247, 248, 249, 250, 251, 253, 253]
```

2026-12-03 247 → 2027-01-02 253（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9a099047053c` · [字段定义](../../DATASET.md)*
