# ArgoHA/D-FINE-seg

⭐ 247 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 个人维护

**实时目标检测/关键点/实例与语义分割训练部署框架**

D-FINE-seg 是一个统一代码库的计算机视觉框架：通过一个 config 标志在检测、实例分割、语义分割、关键点估计四种任务间切换，提供 N 到 X 五种模型规模。工作流覆盖数据集准备（YOLO/COCO JSON/PNG 掩码标注）、训练（DDP、EMA、AMP、知识蒸馏、多通道 RGB+热红外输入）、导出（ONNX、TensorRT、OpenVINO、CoreML）与多后端推理，并附带预训练权重自动下载、ByteTrack 跟踪与 SAM3 自动标注。C++ 核心 libdfine.so 依赖 CUDA/TensorRT，面向嵌入式部署。注意从 Cityscapes 权重微调的模型继承其非商业条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 config 标志（task）切换检测/实例分割/语义分割/关键点四种任务
- 导出与部署支持 ONNX、TensorRT、OpenVINO、CoreML 多后端
- 支持 RGB+热红外/深度/NIR 的 4 通道 .npy 输入训练
- C++ 核心 libdfine.so 含融合 CUDA 前后处理，面向机器人与 Jetson 部署

## 适用场景

- 训练自定义数据集的目标检测或实例分割模型
- 训练语义分割模型并导出 TensorRT 引擎部署到边缘设备
- 做多模态输入（RGB+热成像）的目标检测
- 训练人体关键点/姿态估计模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L21: D-FINE-seg is a framework for real-time **object detection**, **keypoint estimation**, **instance** and **semantic 
> L27: - End-to-end workflow - dataset prep -> training (DDP, EMA, AMP, mosaic) -> export (ONNX, TensorRT, OpenVINO, CoreM
> L54: pip install dfine-seg           # inference + training

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-05"]
    y-axis "stars" 217 --> 249
    line [224, 219, 224, 225, 226, 227, 242, 245, 247, 247]
```

2026-11-02 224 → 2026-12-05 247（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `285e47e4014b` · [字段定义](../../DATASET.md)*
