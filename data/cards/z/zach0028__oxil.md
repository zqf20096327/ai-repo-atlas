# zach0028/oxil

⭐ 172 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**面向 Apple Silicon 用户的本地 LLM/VLM 推理引擎**

OXIL 是一个用纯 Rust 编写、直接调用 Metal 4 内核的本地推理引擎，目标平台为 M1–M6 系列 Apple Silicon Mac。它提供本地服务器（oxil-server，独立二进制，无 Python 依赖）、OpenAI 与 Anthropic 兼容的 SSE 接口、连续批处理（B=1..32）、会话热池、GPU 量化 CLI（oxil quantize）与基准评测命令（oxil bench --eval --share）。运行 Mistral 5 Nano 95B、Qwen4-35B、Qwen3-4B 等模型，支持视觉与视频含音频输入（内置 Cohere Transcribe ASR）。量化包按内存分档：48GB/64GB/96GB+ Mac 各有对应版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust + Direct Metal 4 内核，零 libmlx 的通用推理引擎
- 兼容 OpenAI 与 Anthropic SSE 接口，支持 B=1..32 连续批处理与 HotSessionPool
- 内置 GPU 量化器（oxil quantize）与基准分享评测（oxil bench --eval --share）
- 支持图片、视频含音频输入，内置 Cohere Transcribe 2.0 Nano ASR

## 适用场景

- 在 Mac 上本地运行长上下文编程 Agent（如 Claude Code、OpenCode）
- 为本地 LLM 服务提供 OpenAI/Anthropic 兼容接口
- 在 48GB/64GB Mac 上运行大参数量模型的量化版本
- 对图片、视频与音频做多模态分析

## 场景标签

`推理引擎` `模型量化` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L32: > **Current scope (`v0.2.0`)**: OXIL runs **`Mistral 5 Nano 95B-A7B`** (Pure Direct Metal 4 end-to-end, including t
> L99: OXIL `v0.2.0` adds a **Pure Direct Metal 4 universal runtime** (zero `libmlx`, fused `BQ=64` prefill attention, `TG

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 187
    line [14, 52, 57, 66, 73, 86, 127, 159, 172]
```

2026-12-14 14 → 2026-12-23 172（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `912ec3d555b6` · [字段定义](../../DATASET.md)*
