# saddam213/TensorStack

⭐ 51 · C# · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/saddam213/TensorStack) · [官网](https://www.tensorstack.ai) · 组织维护

**Windows 上构建 AI 应用的模块化 .NET SDK**

面向 Windows 的模块化 .NET SDK，提供本地 AI 推理的复用组件：文本生成（流式、thinking、tool calls、图像/音频输入）、图像与视频生成、音乐与语音及语音识别、图像超分与边缘/深度/背景移除/姿态提取、视频补帧及媒体处理。通过统一后端模式封装多个运行时（stable-diffusion.cpp、llama.cpp、audio.cpp、vision.cpp、ncnn、HuggingFace），支持 Nvidia/AMD/Intel/CPU 硬件加速与 Python 互操作，以 Nuget 包分发。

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

- 统一后端模式封装 llama.cpp、stable-diffusion.cpp、audio.cpp、vision.cpp、ncnn 等运行时
- 文本生成支持流式、thinking、tool calls 及图像/音频输入
- 图像/视频生成、语音识别、背景移除与姿态提取等管线
- Nvidia、AMD、Intel 与 CPU 硬件加速，支持 Python 互操作

## 适用场景

- 在 Windows 上用 .NET 开发本地 LLM/文生图应用
- 给应用加入语音识别或图像背景移除能力
- 跨多个推理后端保持统一开发接口

## 场景标签

`图像生成` `视频生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L7: A modular .NET SDK for building AI-powered applications on Windows OS.
> L9: TensorStack provides reusable components for local AI inference, text generation, image, video and audio generation,
> L30: Each backend wraps a native or Python runtime behind the same pattern: create a backend for a `VendorType`, initial

## 星数曲线

```mermaid
xychart-beta
    title "saddam213/TensorStack 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-13", "2026-11-16", "2026-11-23", "2026-11-28", "2026-11-29", "2026-12-06"]
    y-axis "stars" 44 --> 52
    line [45, 46, 48, 49, 50, 51, 51]
```

2026-11-06 45 → 2026-12-06 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `549e6a426c23` · [字段定义](../../DATASET.md)*
