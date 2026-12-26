# ooples/AiDotNet

⭐ 76 · C# · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**.NET/C# 机器学习库：提供训练、推理与多类模型实现**

以 NuGet 包分发的 .NET AI/ML 框架，覆盖神经网络、经典机器学习（分类/回归/聚类）、计算机视觉、音频、视频、强化学习、扩散模型、LoRA 与 RAG 组件等模型族；README 声明计数来自编译程序集。通过 AiModelBuilder 配置模型与预处理，支持分布式训练与多 GPU，提供 GPU 后端可选加速包，托管 .NET 张量引擎下无需原生依赖即可运行。要求 .NET 8.0+ 或 .NET Framework 4.7.1+。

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

- 提供神经网络、经典 ML、视觉、音频、视频、RL 等多模型族实现
- dotnet add package AiDotNet 安装，附可选原生加速包（CLBlast/oneDNN）
- 支持 CUDA、HIP、Metal、OpenCL、Vulkan、WebGPU 后端与多 GPU 分布式训练
- README 自述模型计数来自编译程序集统计

## 适用场景

- 在 .NET 应用中做分类、回归、聚类预测
- 在 C# 中运行目标检测、语音识别等模型
- 用 LoRA 微调或训练强化学习智能体

## 场景标签

`RAG` `语音识别` `目标检测` `微调` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L84: dotnet add package AiDotNet
> L97: **Requirements:** .NET 10.0 / .NET 8.0+ (or .NET Framework 4.7.1+)

## 星数曲线

```mermaid
xychart-beta
    title "ooples/AiDotNet 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-11-27 75 → 2026-12-26 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a50c10f98d5` · [字段定义](../../DATASET.md)*
