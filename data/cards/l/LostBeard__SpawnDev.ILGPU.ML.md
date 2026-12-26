# LostBeard/SpawnDev.ILGPU.ML

⭐ 28 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/LostBeard/SpawnDev.ILGPU.ML) · [官网](https://lostbeard.github.io/SpawnDev.ILGPU.ML/) · 个人维护

**面向 .NET 开发者的多后端神经网络推理与训练引擎**

以 C# 内核通过 SpawnDev.ILGPU 编译到 WebGPU、WebGL、Wasm、CUDA、OpenCL 与 SIMD CPU 六种后端的 .NET 推理与训练引擎。支持 ONNX、TFLite、GGUF、SafeTensors 等 7 种模型格式的自动检测与统一图 IR；提供图像生成、视频生成、文本转 3D、LLM 对话、语音识别/合成、视觉管线与 GGUF 模型 LoRA 微调等能力，并附带 Blazor WebAssembly 在线演示。明确声明不依赖 ONNX Runtime 与原生推理二进制；部分演示页面状态为 partial 或 work in progress。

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

- 一套 C# 内核编译到六种后端（WebGPU/WebGL/Wasm/CUDA/OpenCL/CPU）
- 自动检测 7 种模型格式并统一为同一图 IR，支持 200+ ONNX 算子
- 设备端 LoRA 微调 GGUF 语言模型，输出 PEFT 格式适配器
- 在浏览器内完成文本到 3D、图像/视频生成的全流程推理

## 适用场景

- 在 Blazor WebAssembly 应用中直接运行模型推理，无需服务器
- 在桌面端以 CUDA/OpenCL/CPU 后端运行 ONNX 或 GGUF 模型
- 在 GPU 上对 GGUF 语言模型做 LoRA 微调
- 文本生成图像、视频或带绑定骨骼动画的 3D 模型

## 场景标签

`推理引擎` `微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L23: SpawnDev.ILGPU.ML is an inference and training engine for .NET whose every layer, from matrix multiply to a 5.6B-pa
> L33: - **Seven model formats, auto-detected.** ONNX, TFLite, GGUF, SafeTensors, TensorFlow GraphDef, PyTorch checkpoints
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `389201250321` · [字段定义](../../DATASET.md)*
