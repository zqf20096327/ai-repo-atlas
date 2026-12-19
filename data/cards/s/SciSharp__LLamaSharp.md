# SciSharp/LLamaSharp

⭐ 3,835 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SciSharp/LLamaSharp) · [官网](https://scisharp.github.io/LLamaSharp) · 组织维护 · 中文 README

**C#/.NET 开发者在本地设备运行 LLaMA 类 LLM 的库**

基于 llama.cpp 的跨平台 .NET 库，通过 NuGet 分发主包与预编译后端包（CPU/CUDA/Metal/Vulkan），无需自行编译 C++。提供高层 API 与 RAG 支持，模型需使用 GGUF 格式文件（可从 PyTorch/Huggingface 格式转换或从 Huggingface 下载已转换版本）。README 给出聊天会话示例、GPU 未启用与推理速度等 FAQ 排查指引，并维护与 llama.cpp commit 的版本对应表；若无匹配的预编译后端，可按指南自行编译。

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

- 提供 CPU/CUDA/Metal/Vulkan 预编译后端包，无需编译 C++
- 高层 API 与 RAG 支持，便于在应用中部署 LLM
- 使用 GGUF 格式模型文件，附版本与 llama.cpp commit 对应表
- BotSharp、Langchain、MaIN.NET 等第三方集成与多类应用示例

## 适用场景

- 在 .NET 应用中集成本地 LLM 聊天能力
- 在 Windows/Linux/Mac 的 CPU 或 GPU 上运行 GGUF 模型
- 结合 BotSharp/Langchain 构建应用，或参考 Unity/ASP.NET/Blazor 示例开发

## 场景标签

`聊天机器人` `RAG` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L11: **LLamaSharp is a cross-platform library to run 🦙LLaMA model (and others) on your local device. Based on llama.cpp,
> L44: There are integrations for the following libraries, making it easier to develop your APP. These integrations are de

## 星数曲线

```mermaid
xychart-beta
    title "SciSharp/LLamaSharp 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3824 --> 3838
    line [3827, 3826, 3825, 3826, 3827, 3830, 3831, 3833, 3834, 3836, 3837, 3835, 3835]
```

2026-11-20 3,827 → 2026-12-19 3,835（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f2947219fb4d` · [字段定义](../../DATASET.md)*
