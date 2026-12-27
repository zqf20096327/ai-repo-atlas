# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**面向 .NET 开发者的跨 GPU/浏览器神经网络推理与训练引擎**

纯 C# 实现的 .NET 推理与训练库，内核经 SpawnDev.ILGPU 编译到 WebGPU、WebGL、WebAssembly、CUDA、OpenCL 与 SIMD CPU 六种后端，无需 ONNX Runtime 或原生推理二进制。自动识别 ONNX、TFLite、GGUF、SafeTensors、TensorFlow、PyTorch、Core ML 七种模型格式并统一为同一图 IR，含 200+ ONNX 算子与图优化器。支持文生图、视频生成、3D 生成、LLM 推理、语音识别/合成及 GGUF 模型的端上 LoRA 微调。要求 .NET 10。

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

- 同一代码库编译到六种后端（WebGPU/WebGL/Wasm/CUDA/OpenCL/CPU）
- 自动识别七种模型格式，统一为同一 ModelGraph IR
- GGUF LLM 推理与 LoRA 微调（PEFT 适配器格式）
- Blazor WebAssembly 浏览器内运行，模型权重流式加载入 GPU

## 适用场景

- 在 Blazor WebAssembly 应用中做端上推理，数据不出用户设备
- 在 Windows/Linux/macOS 桌面上用同一套 C# 代码跑 CUDA 或 OpenCL
- 读取 ONNX/TFLite/GGUF 等多来源模型文件做推理或检查算子兼容性
- 在设备上对 GGUF 语言模型做 LoRA 微调

## 场景标签

`推理引擎` `微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L32: - **One codebase, six backends.** WebGPU, WebGL, WebAssembly, CUDA, OpenCL and CPU (the Velocity SIMD backend by de
> L136: |**Tooling**|Model inspector (header-only streaming), op-compatibility reports, per-node timing, an Ollama-compati

## 星数曲线

```mermaid
xychart-beta
    title "LostBeard/SpawnDev.ILGPU.ML 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-14", "2026-12-27"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-28 26 → 2026-12-27 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `de4ca386f682` · [字段定义](../../DATASET.md)*
