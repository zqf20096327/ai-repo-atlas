# ArgoHA/D-FINE-seg

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 组织维护

**给视觉开发者的实时检测/分割/关键点一体化框架**

统一代码库支持四种任务的目标检测、关键点估计、实例分割与语义分割，通过一个配置标志切换，提供 N 到 X 五种模型规模。工作流覆盖数据准备（YOLO/COCO 格式）、训练（DDP、EMA、AMP、知识蒸馏）、导出（ONNX/TensorRT/OpenVINO/CoreML）与多后端推理，各任务提供 COCO/Cityscapes 预训练权重并可从 Hugging Face 自动下载。C++ 核心库面向机器人与 Jetson 嵌入式部署，依赖仅 CUDA 与 TensorRT。Cityscapes 权重衍生模型继承其非商用条款。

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

- 一个配置标志切换 detect/segment/sem_seg/kpts 四种任务
- 支持 RGB+热成像/深度/NIR 的多通道 .npy 输入训练
- C++ 核心 libdfine.so 提供 TensorRT 与融合 CUDA 前后处理，面向 Jetson 部署
- 附带 ByteTrack 跟踪、SAM3 自动标注、INT8 量化

## 适用场景

- 训练自定义数据集的实例分割或语义分割模型
- 导出 TensorRT/OpenVINO 引擎部署到边缘设备
- 训练人体关键点或自定义关键点检测模型
- RGB+热成像多模态输入的检测任务

## 场景标签

`目标检测` `模型训练` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L21: D-FINE-seg is a framework for real-time **object detection**, **keypoint estimation**, **instance** and **semantic 
> L27: - End-to-end workflow - dataset prep -> training (DDP, EMA, AMP, mosaic) -> export (ONNX, TensorRT, OpenVINO, CoreM
> L44: - **C++ core** - `libdfine.so` for all four tasks: TensorRT plus fused CUDA pre/postprocessing, no dependencies bey

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-13", "2026-12-18"]
    y-axis "stars" 224 --> 250
    line [226, 227, 242, 245, 247, 248, 248]
```

2026-11-19 226 → 2026-12-18 248（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `625238e9d712` · [字段定义](../../DATASET.md)*
