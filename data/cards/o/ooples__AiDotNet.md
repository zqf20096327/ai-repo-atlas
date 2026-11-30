# ooples/AiDotNet

⭐ 75 · C# · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ooples/AiDotNet) · [官网](https://www.aidotnet.dev) · 个人维护

**.NET 平台的 AI/ML 框架库，覆盖训练与推理**

以 C# 编写的 .NET AI/ML 库，自称包含 2,100+ 个模型类型（按编译程序集中带 [ModelDomain] 属性的公共类型统计），覆盖神经网络、经典 ML、视觉、音频、视频、强化学习、扩散模型、LoRA、RAG 等家族。张量引擎为托管 .NET 实现，可选安装 oneDNN、CLBlast 等原生加速包与多种 GPU 后端。通过 NuGet 包安装，要求 .NET 10.0/.NET 8.0+ 或 .NET Framework 4.7.1+。README 含按任务分类的快速入口与多个代码示例。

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

- 按编译程序集统计 2,100+ 模型、10,500+ 公共类型
- GPU 后端支持 CUDA、HIP、Metal、OpenCL、Vulkan、WebGPU
- 可选原生加速包（oneDNN、CLBlast），无加速包时用托管内核运行
- 覆盖分类、回归、聚类、CV、音频、视频、RL、时序等任务快速入口

## 适用场景

- 在 .NET 应用中做分类、回归、聚类等经典机器学习
- 用 C# 跑目标检测、OCR、姿态估计等视觉任务
- 接入 Whisper 语音识别与 TTS 音频处理
- 构建 RAG 应用或微调 LoRA

## 场景标签

`RAG` `微调` `目标检测` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: ### The Most Comprehensive AI/ML Framework for .NET
> L83: dotnet add package AiDotNet
> L96: **Requirements:** .NET 10.0 / .NET 8.0+ (or .NET Framework 4.7.1+)

## 星数曲线

```mermaid
xychart-beta
    title "ooples/AiDotNet 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30"]
    y-axis "stars" 60 --> 76
    line [61, 68, 71, 75, 75]
```

2026-10-28 61 → 2026-11-30 75（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b4d8c7826146` · [字段定义](../../DATASET.md)*
