# ooples/AiDotNet

⭐ 76 · C# · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**.NET 开发者的 C# AI/ML 库：训练与推理多类模型**

以 NuGet 包分发的 C# 机器学习库，覆盖神经网络、分类/回归/聚类、计算机视觉、音频、视频、强化学习、扩散模型、RAG、LoRA 微调与时间序列等模型族，README 称模型计数来自编译程序集（2,100+ 个带 [ModelDomain] 属性的公共类型）。提供 AiModelBuilder 构建器 API 与示例工程；张量引擎为托管 .NET 实现，可通过可选 NuGet 包接入 oneDNN、CLBlast 等原生加速后端；要求 .NET 10.0/.NET 8.0+ 或 .NET Framework 4.7.1+。README 中含与 PyTorch、TorchSharp、TensorFlow.NET 的对比表述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按模型域组织的多族模型：NN、经典 ML、视觉、音频、视频、RL、扩散、RAG、LoRA
- dotnet add package 安装，原生加速（oneDNN/CLBlast 等）为可选 NuGet 包
- 托管 .NET 张量引擎，另有 CUDA/HIP/Metal/OpenCL/Vulkan/WebGPU 后端条目
- 提供按任务索引的 Quick Start 与示例代码

## 适用场景

- 在 .NET 应用中做分类、回归、聚类预测
- 在 C# 中运行目标检测、语音识别、图像生成等模型
- 用 LoRA/QLoRA 微调语言模型
- 在 .NET 环境训练强化学习智能体

## 场景标签

`微调` `强化学习` `目标检测` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L27: |Models (all families)|**2,100+**|
> L84: dotnet add package AiDotNet

## 星数曲线

```mermaid
xychart-beta
    title "ooples/AiDotNet 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-10", "2026-12-11"]
    y-axis "stars" 60 --> 77
    line [61, 68, 71, 75, 76, 76]
```

2026-11-12 61 → 2026-12-11 76（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d8c67c17e2be` · [字段定义](../../DATASET.md)*
