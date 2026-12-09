# saddam213/TensorStack

⭐ 51 · C# · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/saddam213/TensorStack) · [官网](https://www.tensorstack.ai) · 个人维护

**给 .NET 开发者在 Windows 上做本地 AI 应用的模块化 SDK**

面向 Windows 的模块化 .NET SDK，提供本地 AI 推理、文本生成、图像/视频/音频生成、媒体处理与硬件加速的可复用组件。通过统一的 Backend 模式封装多个原生运行时（llama.cpp、stable-diffusion.cpp、audio.cpp、vision.cpp、ncnn），按 VendorType 创建后端、初始化后加载 pipeline。文本生成支持流式、thinking、tool calls 与图像/音频输入；硬件加速覆盖 Nvidia、AMD、Intel 与 CPU。要求 Windows 10 (1809)+ x64 与 .NET 10。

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

- 多后端统一封装：llama.cpp / stable-diffusion.cpp / audio.cpp / vision.cpp / ncnn
- 文本生成支持流式输出、thinking、tool calls 与图像/音频输入
- 支持 Nvidia、AMD、Intel 与 CPU 的硬件加速
- 提供图像放大、边缘/深度/背景移除/姿态提取等视觉 pipeline

## 适用场景

- 在 .NET 应用中集成本地 LLM 文本生成与 tool calls
- 在 Windows 桌面端本地生成图像、视频与音乐/语音
- 实现背景移除、姿态提取、视频插帧等媒体处理功能

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: A modular .NET SDK for building AI-powered applications on Windows OS.
> L9: TensorStack provides reusable components for local AI inference, text generation, image, video and audio generation,
> L29: Each backend wraps a native runtime behind the same pattern: create a backend for a `VendorType`, initialize it, th

## 星数曲线

```mermaid
xychart-beta
    title "saddam213/TensorStack 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-16", "2026-11-23", "2026-11-28", "2026-11-29", "2026-12-09"]
    y-axis "stars" 44 --> 52
    line [45, 46, 48, 49, 50, 51, 51]
```

2026-11-10 45 → 2026-12-09 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c3c3c04c4b76` · [字段定义](../../DATASET.md)*
