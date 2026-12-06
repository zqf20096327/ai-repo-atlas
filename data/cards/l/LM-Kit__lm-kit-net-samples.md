# LM-Kit/lm-kit-net-samples

⭐ 56 · C# · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/LM-Kit/lm-kit-net-samples) · [官网](https://lm-kit.com/) · 组织维护

**LM-Kit.NET 的可运行 C# 示例集：离线模型/RAG/Agent 开发参考**

为 LM-Kit.NET（面向 .NET 的嵌入式私有 AI 运行时）提供的可运行 C# 示例仓库，按能力支柱组织：Agent、文档智能、视觉多模态、RAG、文本分析、语音转写、文本生成、模型优化等。每个示例通过 git clone 与 dotnet run 运行，首次运行自动下载模型并缓存，自动选择本机后端（CUDA/Vulkan/Metal/CPU），无 API key、无云端调用。目标为 .NET 8+，通过 NuGet 包引用 LM-Kit.NET，免费 Community Edition 许可需另行获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按能力支柱组织的可运行示例：Agent、RAG、文档智能、视觉、语音等 10 类
- 离线运行：无 API key、无云端调用，模型首次运行自动下载并缓存
- 自动选择后端：CUDA、Vulkan、Metal 或 CPU，支持多 GPU 与 CPU 回退
- 集成示例覆盖 Microsoft.Extensions.AI 与 Semantic Kernel

## 适用场景

- 在 .NET 应用中接入本地大模型推理、RAG 与 Agent 能力
- 参考示例实现 PDF 问答、OCR、语音转写等文档与多模态功能
- 评估 LM-Kit.NET 在自有硬件上的离线部署方式

## 场景标签

`RAG` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: Runnable C# examples for LM-Kit.NET, the Embedded Private AI Runtime for .NET: models, agents, RAG, search, document
> L5: Every sample runs offline, on your own hardware, with no API keys and no cloud calls. Clone, `dotnet run`, done.
> L11: Samples are organized by LM-Kit capability pillar. Open any folder for runnable projects and per-sample readmes.

## 星数曲线

```mermaid
xychart-beta
    title "LM-Kit/lm-kit-net-samples 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-16", "2026-12-06"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-06 55 → 2026-12-06 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0667572dddce` · [字段定义](../../DATASET.md)*
