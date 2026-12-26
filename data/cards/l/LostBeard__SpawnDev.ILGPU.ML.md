# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**供 .NET/Blazor 开发者使用的多后端神经网络推理与训练引擎**

基于 SpawnDev.ILGPU 的 .NET 推理与训练引擎：C# 编写的内核经 ILGPU 编译为 WGSL、GLSL、PTX、OpenCL C、WebAssembly 或 SIMD CPU 代码，在浏览器（Blazor WebAssembly）与桌面运行，无需 ONNX Runtime 或原生推理二进制。自动识别 ONNX、TFLite、GGUF、SafeTensors、PyTorch 等 7 种模型格式并统一为图 IR，支持 200+ ONNX 算子、图优化器、GGUF LLM 推理、Whisper 语音转写、LoRA 微调。要求 .NET 10，通过 NuGet 安装。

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

- 一份 C# 代码库编译到 WebGPU、WebGL、Wasm、CUDA、OpenCL、CPU 六种后端
- 7 种模型格式自动检测并统一为图 IR，含 200+ ONNX 算子与图优化器
- GGUF LLM 推理（KV-cache、量化）与 LoRA 微调，适配 PEFT 格式
- 提供模型检查器、算子兼容性报告与 Ollama 兼容 GGUF 服务器示例

## 适用场景

- 在浏览器端离线运行图像/视频生成、语音与 LLM 推理
- 在 .NET 桌面应用中接入 ONNX/GGUF 模型并跨 GPU 后端运行
- 在设备上对 GGUF 语言模型做 LoRA 微调
- 对模型文件做架构检查与算子兼容性评估

## 场景标签

`推理引擎` `微调` `语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L32: - **One codebase, six backends.** WebGPU, WebGL, WebAssembly, CUDA, OpenCL and CPU (the Velocity SIMD backend by de
> L63: dotnet add package SpawnDev.ILGPU.ML

## 星数曲线

```mermaid
xychart-beta
    title "LostBeard/SpawnDev.ILGPU.ML 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-14", "2026-12-26"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-27 26 → 2026-12-26 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bcad141a4bf4` · [字段定义](../../DATASET.md)*
