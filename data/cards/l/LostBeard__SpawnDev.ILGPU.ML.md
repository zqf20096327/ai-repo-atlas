# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**.NET 跨后端神经网络推理与训练引擎，浏览器/桌面可用**

基于 SpawnDev.ILGPU 的 .NET 机器学习推理与训练库：C# 编写的内核经编译运行于 WebGPU、WebGL、WebAssembly、CUDA、OpenCL 与 SIMD CPU 六种后端。自动检测并加载 ONNX、TFLite、GGUF、SafeTensors、TensorFlow、PyTorch、Core ML 七种模型格式，统一为同一图 IR，提供 200+ ONNX 算子与图优化器。支持文生图、文生视频、文生 3D、GGUF 对话、Whisper 语音识别、TTS 及 LoRA 微调训练。依赖 .NET 10，无 ONNX Runtime 等原生推理二进制。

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

- 一套 C# 代码库运行于 WebGPU/WebGL/Wasm/CUDA/OpenCL/CPU 六后端
- 七种模型格式自动检测，统一 lowering 到一个图 IR
- 支持设备端 LoRA 微调 GGUF 语言模型（PEFT 适配器格式）
- 浏览器内完整运行文生图/视频/3D 管线，数据不出本机

## 适用场景

- 在 Blazor WebAssembly 应用中离线运行图像生成与对话模型
- 用一套 .NET 代码在桌面 GPU 与浏览器间复用同一模型
- 在 GPU 上对 GGUF 语言模型做 LoRA 微调
- 直接加载 ONNX/GGUF 等文件做检测、分割、深度估计等视觉任务

## 场景标签

`推理引擎` `微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L32: - **One codebase, six backends.** WebGPU, WebGL, WebAssembly, CUDA, OpenCL and CPU (the Velocity SIMD backend by de

## 星数曲线

```mermaid
xychart-beta
    title "LostBeard/SpawnDev.ILGPU.ML 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-04 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9a32048fce49` · [字段定义](../../DATASET.md)*
