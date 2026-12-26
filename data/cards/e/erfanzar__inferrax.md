# erfanzar/inferrax

⭐ 789 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/erfanzar/inferrax) · 个人维护

**Apple Silicon 上的 Rust+Metal LLM 推理与 OpenAI/Anthropic 服务引擎**

用 Rust 与 Metal 4.1 从零实现的 inference-only LLM 引擎与 OpenAI/Anthropic 兼容服务器，通过只读 mmap 直接读取 MLX SafeTensors 检查点，不依赖 Python、MLX 运行时或 llama.cpp。核心机制包括有界选择性 MoE 驻留（SLRU GPU slab 池）、route-only prefill、加载时共享权重量化（MXFP4/NVFP4 等 12 种格式）与 DFlash2/MTP 投机解码；在 32–36 GiB 内存的 M5 Pro 上以约 23 GiB 物理内存承载 95B-A7B MoE 模型。仅支持 Apple Silicon macOS，纯文本推理，多模态附件被归一化为占位符。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 mmap 加载 MLX SafeTensors，无需 Python/MLX 运行时
- 有界 SLRU expert 缓存使 95B-A7B MoE 运行在约 23 GiB 统一内存且 0 swap
- 内置零依赖 OpenAI + Anthropic HTTP/SSE 服务器与多检查点滚动前缀缓存
- 支持 DFlash2 与原生 MTP 投机解码及 12 种量化格式

## 适用场景

- 在小内存 Mac 上本地运行大型 MoE 模型
- 为 OpenAI SDK 或 Claude Code 提供本地 API 端点
- 对 MLX 格式检查点做基准测试与内存占用分析

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **Inferrax is an inference-only LLM engine and OpenAI/Anthropic server built from scratch in Rust and Metal 4.1. It 
> L50: `inferrax serve` ships with a zero-dependency OpenAI + Anthropic HTTP/SSE server (`/v1/chat/completions`, `/v1/comp

## 星数曲线

```mermaid
xychart-beta
    title "erfanzar/inferrax 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 220 --> 840
    line [271, 645, 789]
```

2026-12-24 271 → 2026-12-26 789（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc2b3a2c8444` · [字段定义](../../DATASET.md)*
