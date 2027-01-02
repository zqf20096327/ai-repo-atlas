# Harsh22-06/ferrum-llm

⭐ 4 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Harsh22-06/ferrum-llm) · 个人维护

**Apple Silicon 上的 Rust 量化 Transformer 推理引擎**

用 Rust 从零实现的量化 Transformer 与多模态视觉推理引擎，不依赖 ML 框架，仅用 5 个运行时 crate。读取 GGUF 格式模型，在 Apple Metal GPU 与 ARM SDOT CPU 上运行 Qwen2/2.5/3、Llama-3、Gemma 1/2/3 架构，支持 Gemma-3 SigLIP 视觉编码与 Apple Vision OCR 回退，内置后缀自动机投机解码。提供 CLI、OpenAI 兼容 HTTP/SSE 服务器及 SwiftUI macOS 原生应用。支持 9 种 GGML 数据类型，Metal 3/4 双路径编译，M1–M4 自动回退。仅面向 Apple Silicon，通过 Releases 预编译包或 cargo 从源码构建。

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

- Metal GPU 与 ARM SDOT CPU 双路径，9 种 GGML 量化数据类型
- 后缀自动机投机解码，与贪心解码逐位一致
- Gemma-3 SigLIP 原生视觉编码与 Apple Vision OCR 回退
- CLI、OpenAI Vision HTTP/SSE 服务器与 SwiftUI macOS 应用

## 适用场景

- 在 Apple Silicon Mac 上本地运行 GGUF 量化模型
- 通过 OpenAI 兼容 SSE 接口提供本地推理服务
- 在 Mac 应用中做多模态图文输入与 OCR

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A scratch quantized Transformer & multimodal vision inference engine in **Rust** for **Apple Silicon**, built with *
> L8: Runs **Qwen2/2.5/3**, **Llama-3**, and **Gemma 1/2/3** (including **native Gemma-3 SigLIP vision**) on **Apple Metal
> L16: ## Install (Apple Silicon)

## 星数曲线

```mermaid
xychart-beta
    title "Harsh22-06/ferrum-llm 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a9722217b6d5` · [字段定义](../../DATASET.md)*
