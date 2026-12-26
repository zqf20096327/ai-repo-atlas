# TheApathy/flux-engine

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/TheApathy/flux-engine) · [官网](https://theapathy.github.io/flux-engine/) · 个人维护

**面向 Blackwell GPU 的 Rust+PTX 本地 LLM 推理引擎与推理服务器**

用 Rust 与定制 Blackwell CUDA/PTX 内核实现的 LLM 推理服务器 flux-server，推理二进制不含 Python。面向 GB10/DGX Spark（sm_121a）、RTX PRO 5000/6000 等 SM120 硬件，也编译 SM103、Apple Silicon Metal 4 与 Slang（Vulkan/WebGPU）后端。提供 OpenAI 与 Anthropic 兼容 API、Ollama 模型发现端点、SSE 流式、连续批处理、MTP/DFlash2 投机解码、NVFP4/FP8/QTIP 量化、radix 前缀缓存、xgrammar 结构化输出、Prometheus 指标与 TUI/Web UI，并以 Z3/TLA+ 模型检查与 CI PTX/SASS 零溢出门禁做不变式检查。许可证为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Rust 单二进制推理服务器，推理路径零 Python 依赖
- OpenAI/Anthropic 兼容 API 加 Ollama 模型发现端点
- NVFP4/FP8/BF16 多精度与 MTP/DFlash2 投机解码，支持最长 1M 上下文
- 19 项 Z3 SMT 证明与 CI PTX/SASS 零溢出门禁等形式化检查机制

## 适用场景

- 在 DGX Spark/GB10 或 RTX PRO 6000 上本地运行 Qwen 等开源模型
- 为已有 OpenAI/Anthropic 客户端提供本地推理 API 接入
- 需要 128K-1M 长上下文与批量推理服务的部署
- 在 Apple Silicon 上通过 Metal 后端运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: **Flux Engine** (`v1.3.4`, `AGPL-3.0-only`) is an independently maintained Rust + CUDA/PTX LLM inference engine bui
> L21: - **Native Rust + Blackwell CUDA/PTX + Typed Multi-Backend Kernels:** Single native inference binary (`flux-server`
> L22: - **Drop-In Serving, Zero-Decode Decisions & Operations:** OpenAI (`/v1/chat/completions`, `/v1/responses`), Anthro

## 星数曲线

```mermaid
xychart-beta
    title "TheApathy/flux-engine 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 22
    line [4, 6, 10, 13, 15, 17, 18, 19, 20, 21, 21]
```

2026-12-06 4 → 2026-12-26 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4ffff742502d` · [字段定义](../../DATASET.md)*
