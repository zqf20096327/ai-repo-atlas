# ArgoHA/D-FINE-seg

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 组织维护

**面向开发者的实时目标检测/分割/关键点训练与部署框架**

D-FINE-seg 是一个覆盖目标检测、关键点估计、实例与语义分割四类任务的实时框架，通过配置项 task 在同一代码库中切换，提供 N 到 X 五种模型规模。工作流覆盖数据准备、训练（DDP、EMA、AMP、mosaic）、导出（ONNX/TensorRT/OpenVINO/CoreML）与多后端推理。提供 C++ 核心库（依赖 CUDA 与 TensorRT）、ROS 2 节点、SAM3 自动标注、ByteTrack 跟踪。PyPI 安装，预训练权重从 Hugging Face 自动下载；Cityscapes 权重继承其非商业条款，商业用途需从 COCO 权重起始。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个配置项切换 detect/segment/sem_seg/kpts 四类任务，五种模型规模
- 训练-导出-推理端到端流程，支持 ONNX/TensorRT/OpenVINO/CoreML 多后端
- C++ 核心库与 ROS 2 节点，面向机器人与 Jetson 部署
- 支持 RGB+热/深度/NIR 四通道输入与 SAM3 自动标注

## 适用场景

- 在自己的数据集上训练检测/实例分割/语义分割/人体关键点模型
- 将模型导出为 TensorRT 引擎部署到 Jetson 或机器人
- 用多通道输入训练 RGB+热成像数据
- 用 SAM3 自动标注生成训练数据

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L21: D-FINE-seg is a framework for real-time **object detection**, **keypoint estimation**, **instance** and **semantic 
> L27: - End-to-end workflow - dataset prep -> training (DDP, EMA, AMP, mosaic) -> export (ONNX, TensorRT, OpenVINO, CoreM
> L44: - **C++ core** - `libdfine_seg.so` for all four tasks: TensorRT plus fused CUDA pre/postprocessing, no dependencies

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-13", "2026-12-19"]
    y-axis "stars" 225 --> 250
    line [227, 242, 245, 247, 248, 248]
```

2026-11-20 227 → 2026-12-19 248（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e9c00ef4880` · [字段定义](../../DATASET.md)*
