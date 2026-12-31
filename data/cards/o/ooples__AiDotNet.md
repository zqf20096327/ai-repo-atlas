# ooples/AiDotNet

⭐ 77 · C# · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**面向 .NET 开发者的 C# AI/ML 库，覆盖训练与推理**

以 NuGet 包发布的 .NET AI/ML 框架，README 统计其包含 2,100+ 模型与 10,700+ 公共类型（来自编译程序集计数），覆盖神经网络、经典 ML、计算机视觉、音频、视频、强化学习、扩散模型、LoRA、RAG 等类别；张量引擎为托管 .NET 实现，可选安装 oneDNN、CLBast 等 native 加速包，GPU 后端声明支持 CUDA、HIP、Metal、OpenCL、Vulkan、WebGPU。要求 .NET 10.0 / 8.0+ 或 .NET Framework 4.7.1+。README 中含与 PyTorch、TorchSharp、TensorFlow.NET 的对比性表述，此处仅作登记不作采信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 2,100+ 模型类型，含 CNN、Transformer、GAN、GNN、扩散模型等架构
- GPU 后端声明支持 CUDA、HIP、Metal、OpenCL、Vulkan、WebGPU
- 托管 .NET 张量引擎，native 加速包（oneDNN/CLBlast）为可选安装
- 提供分类、回归、聚类、目标检测、语音识别、RAG、LoRA 微调等任务的 Quick Start

## 适用场景

- 在 .NET 应用中做分类、回归、聚类等经典机器学习任务
- 在 C# 中运行目标检测、语音识别、OCR 等模型推理
- 训练强化学习智能体或微调 LLM（LoRA/QLoRA）

## 场景标签

`RAG` `目标检测` `微调` `强化学习` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L11: **2,100+ models and 10,700+ public types, counted from the compiled assembly**
> L69: |**Classify data**|Classification|Binary, multi-class, image classification|
> L84: dotnet add package AiDotNet

## 星数曲线

```mermaid
xychart-beta
    title "ooples/AiDotNet 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-12-02 75 → 2026-12-31 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4a6b1adc72c2` · [字段定义](../../DATASET.md)*
