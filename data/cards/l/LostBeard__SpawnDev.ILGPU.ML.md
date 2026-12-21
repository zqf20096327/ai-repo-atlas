# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**.NET 开发者的跨后端神经网络推理与训练引擎**

基于 SpawnDev.ILGPU 的 .NET 推理与训练库：所有层以 C# 内核编写，编译为 WGSL/GLSL/PTX/OpenCL C/Wasm/SIMD，在浏览器（Blazor WebAssembly）与桌面端运行。自动识别 ONNX、TFLite、GGUF、SafeTensors 等 7 种模型格式并统一为图 IR，含图优化器、生成式模型管线与 LoRA 微调。要求 .NET 10，依赖 SpawnDev.ILGPU 与 SpawnDev.SpawnJS；文档明确区分已验证与进行中的模型状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套代码编译到六个后端：WebGPU、WebGL、Wasm、CUDA、OpenCL、CPU
- 自动识别 7 种模型格式并统一为同一图 IR，支持 200+ ONNX 算子
- GGUF LLM 推理（KV-cache）、Whisper 语音识别、Kokoro/ZipVoice 语音合成与克隆
- 设备端 LoRA 微调 GGUF 语言模型，输出 PEFT 格式适配器

## 适用场景

- 在 Blazor WebAssembly 应用中纯浏览器端运行模型，数据不出用户机器
- 用同一套 C# 代码在桌面 GPU（CUDA/OpenCL）与浏览器间切换推理后端
- 加载 ONNX/GGUF 等多来源模型文件做分类、检测、生图、语音等任务
- 在显卡上对 GGUF 语言模型做 LoRA 微调

## 场景标签

`推理引擎` `微调` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L28: You hand it a model file. It detects the format, builds a graph, optimizes it and runs it on whatever accelerator y
> L142: One API loads a model from any ecosystem. Every loader produces the same `ModelGraph`, so each operator, kernel, o

## 星数曲线

```mermaid
xychart-beta
    title "LostBeard/SpawnDev.ILGPU.ML 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-14", "2026-12-21"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-22 26 → 2026-12-21 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c6e1811a17c` · [字段定义](../../DATASET.md)*
