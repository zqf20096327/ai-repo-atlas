# SciSharp/LLamaSharp

⭐ 3,836 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SciSharp/LLamaSharp) · [官网](https://scisharp.github.io/LLamaSharp) · 组织维护 · 中文 README

**在 .NET 应用中本地运行 LLaMA 类模型的 C# 库**

LLamaSharp 是一个跨平台 C#/.NET 库，基于 llama.cpp 在本地设备上运行 LLaMA/LLaVA 等模型，CPU 与 GPU 均可推理。推理能力以预编译 backend 包分发（CPU/CUDA/Metal/Vulkan），用户无需自行编译 C++；模型需使用 GGUF 格式文件，可从 Huggingface 搜索或用 llama.cpp 脚本自行转换。提供高层 API 与 RAG 支持，README 另附聊天示例、FAQ 与版本-llama.cpp commit 对应表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CPU/CUDA/Metal/Vulkan 预编译 backend 包，无需编译 C++
- 使用 GGUF 格式模型文件，支持从 PyTorch/Huggingface 格式转换
- 基于 llama.cpp，CPU 与 GPU 均可推理
- 提供 BotSharp、Langchain、MaIN.NET 等集成与多平台示例

## 适用场景

- 在 C#/.NET 应用中嵌入本地 LLM 聊天功能
- 在 Unity、WPF、Blazor 或 ASP.NET 项目中部署 LLM
- 根据设备选择 CPU/CUDA/Metal/Vulkan 后端运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **LLamaSharp is a cross-platform library to run 🦙LLaMA model (and others) on your local device. Based on llama.cpp,
> L67: To gain high performance, LLamaSharp interacts with native libraries compiled from c++, these are called `backends`

## 星数曲线

```mermaid
xychart-beta
    title "SciSharp/LLamaSharp 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3824 --> 3838
    line [3826, 3825, 3826, 3827, 3830, 3831, 3833, 3834, 3836, 3837, 3835, 3836, 3836]
```

2026-11-23 3,826 → 2026-12-22 3,836（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `887cc4cefd38` · [字段定义](../../DATASET.md)*
