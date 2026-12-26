# ooples/AiDotNet

⭐ 76 · C# · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**.NET 平台的 C# AI/ML 库，覆盖模型训练与推理**

以 NuGet 包分发的 C# AI/ML 框架，README 声称从编译程序集统计出 2,100+ 模型、1,400+ 神经网络架构、390+ 经典 ML 算法，覆盖分类、回归、聚类、计算机视觉、音频、扩散模型、RL、RAG 与 LoRA 微调等任务，按任务提供 Quick Start 入口。运行时为托管 .NET 张量引擎，可通过可选 NuGet 包接入 CLBlast、oneDNN 及多种 GPU 后端加速；支持 .NET 8.0+/.NET Framework 4.7.1+。含入门示例、文档与预训练模型入口。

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

- 2,100+ 模型与 10,700+ 公共类型（自编译程序集统计，L41 说明计数口径）
- 任务导向快速上手表：分类/回归/检测/音频/RAG/微调/RL/时序/分布式
- 可选原生加速包：CLBlast（OpenCL）、oneDNN，缺失时退回托管内核
- GPU 后端覆盖 CUDA、HIP、Metal、OpenCL、Vulkan、WebGPU

## 适用场景

- 在 C#/.NET 项目中做分类、回归、聚类建模
- 用 YOLO、SAM 等模型做图像检测与分割
- 接入 Whisper 做语音识别、VITS 做语音合成
- 用 LoRA/QLoRA 微调 LLM 或搭建 RAG 应用

## 场景标签

`模型训练` `微调` `RAG` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L81: ## Installation
> L84: dotnet add package AiDotNet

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d3d258960c6a` · [字段定义](../../DATASET.md)*
