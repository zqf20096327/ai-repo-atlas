# ArgoHA/D-FINE-seg

⭐ 250 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ArgoHA/D-FINE-seg) · [官网](https://dfine-seg.argoai.space) · 组织维护

**实时目标检测/关键点/实例与语义分割一体框架**

以单一代码库和配置项（task: detect|segment|sem_seg|kpts）覆盖四类视觉任务，提供 N 到 X 五种模型规模与各任务预训练权重。工作流覆盖数据准备（YOLO/COCO 标注、PNG 掩码、多通道 .npy 输入）、训练（DDP、EMA、AMP、知识蒸馏、tiled 训练）到导出（ONNX、TensorRT、OpenVINO、CoreML）与多后端推理，附 C++ 动态库和 ROS 2 节点用于机器人/Jetson 嵌入部署。Apache-2.0，但基于 Cityscapes 权重微调的模型继承其非商用条款。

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

- 一个配置项切换目标检测、实例分割、语义分割、关键点估计四类任务
- pip 安装并自动从 Hugging Face 下载各任务预训练权重
- 提供 C++ 核心（libdfine_seg.so）与 ROS 2 节点，TensorRT 部署下 1080p 帧 S 模型低于 1.4ms
- 多通道输入支持 RGB+热成像/深度/NIR 的 4 通道 .npy 训练

## 适用场景

- 在自己的数据集上训练并导出 ONNX/TensorRT 模型做实时检测或分割
- 在机器人或 Jetson 板上嵌入 C++ 推理库运行四类视觉任务
- 用 RGB+热成像多通道输入训练工业/户外场景模型
- 通过 ROS 2 节点接入相机流做多任务推理

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L21: D-FINE-seg is a framework for real-time **object detection**, **keypoint estimation**, **instance** and **semantic 
> L27: - End-to-end workflow - dataset prep -> training (DDP, EMA, AMP, mosaic) -> export (ONNX, TensorRT, OpenVINO, CoreM

## 星数曲线

```mermaid
xychart-beta
    title "ArgoHA/D-FINE-seg 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 244 --> 251
    line [245, 247, 248, 249, 250]
```

2026-11-24 245 → 2026-12-23 250（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7b6b31723ddf` · [字段定义](../../DATASET.md)*
