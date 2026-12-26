# ArgoHA/D-FINE-seg

⭐ 251 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 组织维护

**给开发者的实时检测/关键点/实例与语义分割训练部署框架**

单一代码库覆盖四类视觉任务，通过一个配置项切换（detect/segment/sem_seg/kpts），提供 N 到 X 五种模型规模。工作流覆盖数据准备、训练（DDP、EMA、AMP、mosaic）、导出（ONNX、TensorRT、OpenVINO、CoreML）与多后端推理。提供各任务预训练权重（Hugging Face 自动下载）、C++ 核心库（依赖 CUDA 与 TensorRT，面向机器人与 Jetson 嵌入）、ROS 2 节点、ByteTrack 跟踪与 SAM3 自动标注。注意：从 Cityscapes 权重微调的模型继承其非商业条款。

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

- 一个配置项切换检测/实例分割/语义分割/关键点四任务，五个模型规模
- 导出 ONNX/TensorRT/OpenVINO/CoreML 并提供多后端基准推理
- C++ 核心库 libdfine_seg.so 可嵌入机器人与 Jetson，另提供 ROS 2 节点
- 支持 RGB+热成像/深度/NIR 多通道输入训练

## 适用场景

- 训练自定义目标检测、分割或人体关键点模型
- 导出 TensorRT 引擎部署到边缘设备与 Jetson
- 用 RGB+热成像多通道数据训练检测模型
- 在 ROS 2 机器人系统中接入四类视觉任务推理

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L21: D-FINE-seg is a framework for real-time **object detection**, **keypoint estimation**, **instance** and **semantic 
> L27: - End-to-end workflow - dataset prep -> training (DDP, EMA, AMP, mosaic) -> export (ONNX, TensorRT, OpenVINO, CoreM
> L44: - **C++ core** - `libdfine_seg.so` for all four tasks: TensorRT plus fused CUDA pre/postprocessing, no dependencies

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 246 --> 252
    line [247, 248, 249, 250, 251, 251]
```

2026-11-27 247 → 2026-12-26 251（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4609b22bbe85` · [字段定义](../../DATASET.md)*
