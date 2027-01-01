# tinjakr/mometal

⭐ 43 · Objective-C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tinjakr/mometal) · 个人维护

**Apple Silicon 本地 LLM 推理引擎：ANE+GPU 协同、零运行时依赖**

以 C++20/Objective-C++/Metal 编写的 Apple Silicon 本地推理引擎，将多量化格式的通用块执行引擎、离线编译的 Metal 着色器、CoreML 神经引擎 prefill、推测解码与前缀缓存封装进单一原生二进制。内置基于 Metal 的语音转文字模块，提供 OpenAI 与 Anthropic 兼容的 HTTP 服务器端点，并附带进程内链接的原生 macOS 助手应用。构建需要 macOS 15+、Xcode Metal 工具链与 CMake ≥3.24，无 Python 与外部库依赖。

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

- 零运行时依赖：纯 C++20 仅链接 Apple 公开系统框架
- ANE + GPU 异构执行：权重共享、CoreML prefill 与并行 ViT
- 31 种原生量化格式（MLX/FP8/GGUF 等）与 safetensors/GGUF 读取
- 内置 Metal 语音转文字与 OpenAI/Anthropic 兼容 HTTP 服务器

## 适用场景

- 在 Mac 上离线运行 Qwen、Llama、Mistral 等开源模型
- 为本地模型提供 OpenAI/Anthropic 兼容 API 供客户端调用
- 在 Apple Silicon 上做语音转文字而无需 Python 环境

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: A zero-dependency C++20, Objective-C++, Metal, and Apple Neural Engine (ANE) inference engine for Apple Silicon.
> L10: `mometal` pairs a universal multi-quant block execution engine (`BlockGraphModel`) with offline-compiled Metal GPU 
> L23: - **Coding-Agent OpenAI & Anthropic HTTP Server:** `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1

## 星数曲线

```mermaid
xychart-beta
    title "tinjakr/mometal 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 44
    line [29, 30, 34, 36, 37, 39, 40, 41, 42, 43, 43]
```

2026-12-03 29 → 2027-01-01 43（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6aa9dc3bc011` · [字段定义](../../DATASET.md)*
