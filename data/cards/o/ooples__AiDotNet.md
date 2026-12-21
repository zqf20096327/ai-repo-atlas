# ooples/AiDotNet

⭐ 76 · C# · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**.NET 开发者的 C# AI/ML 库，覆盖多类模型训练与推理**

以 NuGet 包分发的 C# AI/ML 框架，自称包含 2,100+ 模型与 10,600+ 公共类型，计数来自编译程序集中带 [ModelDomain] 特性的公共具体类型。功能覆盖神经网络、经典 ML、计算机视觉、音频、视频、强化学习、扩散模型、RAG 与 LoRA 微调等任务，每类附 C# 代码示例。张量引擎为托管 .NET 实现，另提供可选原生加速包（oneDNN、CLBlast）与 GPU 后端。要求 .NET 10.0/8.0+ 或 .NET Framework 4.7.1+。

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

- 2,100+ 模型、1,400+ 神经网络架构、390+ 经典 ML 算法（计数来自编译程序集）
- 覆盖视觉检测/分割、语音识别/合成、视频生成、RL 智能体等任务并提供代码示例
- 托管 .NET 张量引擎，可选原生加速包（oneDNN/CLBlast）与 CUDA/HIP/Metal 等 GPU 后端
- 通过 dotnet add package 安装，支持 .NET 8.0+ 与 .NET Framework 4.7.1+

## 适用场景

- 在 .NET/C# 项目中做分类、回归、聚类等机器学习任务
- 用 C# 调用 YOLO 等模型做图像目标检测
- 在 C# 应用中集成 Whisper 语音识别或 TTS
- 构建带向量检索的 RAG 聊天应用或用 LoRA 微调 LLM

## 场景标签

`模型训练` `微调` `强化学习` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L39: |GPU backends|**CUDA, HIP, Metal, OpenCL, Vulkan, WebGPU**|
> L97: **Requirements:** .NET 10.0 / .NET 8.0+ (or .NET Framework 4.7.1+)

## 星数曲线

```mermaid
xychart-beta
    title "ooples/AiDotNet 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-10", "2026-12-21"]
    y-axis "stars" 67 --> 77
    line [68, 71, 75, 76, 76]
```

2026-11-22 68 → 2026-12-21 76（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8d12eb6dd71f` · [字段定义](../../DATASET.md)*
