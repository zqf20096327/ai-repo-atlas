# saddam213/TensorStack

⭐ 52 · C# · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/saddam213/TensorStack) · [官网](https://www.tensorstack.ai) · 组织维护

**Windows 上的 .NET 本地生成式 AI SDK，支持文本/图像/视频/音频**

面向 Windows 的模块化 .NET SDK，为构建 AI 应用提供可复用组件：本地推理、文本生成、图像/视频/音乐/语音生成、媒体处理与硬件加速，统一后端加载模式（按 VendorType 创建 backend、初始化、加载 pipeline）。按后端拆分为多个 NuGet 包，分别封装 llama.cpp、stable-diffusion.cpp、audio.cpp、vision.cpp、ncnn、FastFlowLM 等原生运行时。要求 Windows 10 1809+ x64 与 .NET 10，外部依赖 ffmpeg 等库；TensorStack-AI 官方参考应用为 Amuse。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地多后端推理：llama.cpp、stable-diffusion.cpp、audio.cpp、vision.cpp、ncnn、FastFlowLM
- 文本生成支持流式、thinking、工具调用与图像/音频输入
- Nvidia/AMD/Intel GPU、AMD Ryzen AI NPU 与 CPU 硬件加速
- 图像/视频/音频处理管线：放大、边缘/深度/姿态提取、去背景、补帧

## 适用场景

- 在 Windows 本地用 C# 开发文本/图像/音频生成应用
- 为 .NET 应用接入 GGUF 语言模型与图像生成模型
- 利用 NPU/GPU 加速在消费级硬件上做本地推理

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L7: A modular .NET SDK for building AI-powered applications on Windows OS.
> L9: TensorStack provides reusable components for local AI inference, text generation, image, video and audio generation,
> L29: Each backend wraps a native runtime behind the same pattern: create a backend for a `VendorType`, initialize it, th

## 星数曲线

```mermaid
xychart-beta
    title "saddam213/TensorStack 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-23", "2026-12-25"]
    y-axis "stars" 48 --> 53
    line [49, 50, 51, 52, 52]
```

2026-11-26 49 → 2026-12-25 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5f77dd56e318` · [字段定义](../../DATASET.md)*
