# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**.NET 跨后端神经网络推理与训练引擎**

面向 .NET 开发者的推理与训练库：全部计算层以 C# kernel 编写，经 SpawnDev.ILGPU 编译为 WebGPU、WebGL、Wasm、CUDA、OpenCL 或 SIMD CPU 代码，同一套代码与模型可在浏览器（Blazor WebAssembly）与桌面运行。自动识别 ONNX、TFLite、GGUF、SafeTensors、TF GraphDef、PyTorch、Core ML 七种格式并统一为图 IR，提供 200+ ONNX 算子与图优化器，覆盖图像/视频/3D 生成、GGUF LLM、语音与 LoRA 训练。通过 NuGet 安装，要求 .NET 10。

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

- 一套 C# kernel 编译到 WebGPU/WebGL/Wasm/CUDA/OpenCL/CPU 六种后端
- 七种模型格式自动检测并统一为同一图 IR
- 支持 GGUF LLM 推理、Whisper 语音识别、TTS 与图像/视频/3D 生成
- 支持在设备上进行 GGUF 模型的 LoRA 微调（PEFT 格式适配器）

## 适用场景

- 在 Blazor WebAssembly 应用里让模型完全在用户设备上运行
- 在 Windows/Linux/macOS 桌面上用 CUDA 或 OpenCL 跑模型推理
- 用一套 .NET 代码加载 ONNX/GGUF/SafeTensors 等多来源模型
- 在浏览器页签内做小网络的训练与 LoRA 微调

## 场景标签

`推理引擎` `微调` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L33: - **Seven model formats, auto-detected.** ONNX, TFLite, GGUF, SafeTensors, TensorFlow GraphDef, PyTorch checkpoints
> L60: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "LostBeard/SpawnDev.ILGPU.ML 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-14", "2026-12-24"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-25 26 → 2026-12-24 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d107bb297af9` · [字段定义](../../DATASET.md)*
