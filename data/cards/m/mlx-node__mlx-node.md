# mlx-node/mlx-node

⭐ 171 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/mlx-node/mlx-node) · [官网](https://mlx.void.app) · 组织维护

**在 Node.js 中运行 MLX 模型的推理/训练运行时**

从 Node.js/TypeScript 运行 Apple MLX 模型的工具链，原生层由 Rust 和 C++ 实现，运行时不依赖 Python。提供语言与多模态推理（文本、视觉、ASR、TTS、嵌入、重排）、实现 OpenAI 风格端点的 HTTP 服务器、模型转换与量化，以及 GRPO/SFT 训练包。主目标平台为 Apple Silicon（Metal），Linux/Windows ARM64 上的 NVIDIA CUDA 路径为实验性、需源码编译，仅支持推理且无预编译二进制。主要面向在本地运行与训练模型的 JavaScript/TypeScript 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Node.js 下运行 MLX 模型：语言、视觉、ASR、TTS、嵌入与重排推理
- HTTP 服务器实现 /v1/responses、/v1/messages、/v1/audio/* 等端点，支持连续批处理与调度队列
- 包含 GRPO（grpo/dapo/dr_grpo/bnpo 损失）与 SFT 训练包
- 直接读取 GGUF 并在内存中无损重排为 MLX 布局

## 适用场景

- 在 Mac 上通过本地 HTTP 服务托管多模态模型
- 在 TypeScript 项目中直接加载模型做聊天、OCR 或语音转写
- 对 Qwen 系列模型做 GRPO/SFT 微调训练
- 本地模型驱动的编码 Agent（mlx agent / mlx launch claude）

## 场景标签

`多模态` `微调` `模型量化` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L8: MLX-Node runs MLX models from Node.js. It includes language and multimodal inference, an HTTP server, model conversi
> L10: The main target is Apple Silicon with Metal. CUDA source builds are available for Linux on NVIDIA DGX Spark and Win
> L120: |macOS, Apple Silicon|Metal|Inference, training, and multimodal|
> L121: |Linux aarch64, NVIDIA GB10|CUDA|Experimental, inference only|

## 星数曲线

```mermaid
xychart-beta
    title "mlx-node/mlx-node 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 165 --> 172
    line [166, 167, 168, 170, 171, 171]
```

2026-10-27 166 → 2026-11-29 171（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `38d3429e617c` · [字段定义](../../DATASET.md)*
