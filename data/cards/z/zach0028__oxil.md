# zach0028/oxil

⭐ 275 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护 · 中文 README

**为 Apple Silicon 用户提供纯 Rust+Metal 4 的本地 LLM/VLM 推理引擎**

OXIL 是面向 Apple Silicon（M1–M6）的底层 LLM/VLM 推理引擎，以纯 Rust 与 Direct Metal 4 内核实现，支持 Mistral 5 Nano 95B、Qwen4 等模型的长上下文、连续批处理、KV 量化与 SSD 冷恢复，并提供 OpenAI/Anthropic SSE 兼容的 oxil-server 与量化、评测 CLI。定位场景是在 48–96 GB Mac 上本地运行长上下文编码 agent 与音视频分析；当前版本 v0.2.0，性能数据基于 2021 M1 Max 64 GB 测得。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust + Direct Metal 4 内核，含零 libmlx 通用引擎（Muse Glimmer 1.5、Qwen3-4B）
- 支持 ~1M token 长上下文、24 s SSD 冷恢复与零交换的 KV 量化方案
- OpenAI 与 Anthropic SSE 兼容接口，B=1..32 连续批处理与 HotSessionPool/HotFork
- 内置 Cohere Transcribe 2.0 Nano ASR，支持带音频视频的端到端分析

## 适用场景

- 在 64 GB MacBook 上本地运行长上下文编码 agent（OpenCode、Claude Code）
- 在 48 GB Mac 上运行 Mistral 5 Nano 95B 进行本地推理
- 本地部署批量推理服务并通过 oxil bench 提交社区基准报告
- 本地分析照片与含音频的视频内容

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L4:  Pure Rust + Direct Metal 4 kernels for Apple Silicon (M1 to M6).
> L32: > **Current scope (`v0.2.0`)**: OXIL runs **`Mistral 5 Nano 95B-A7B`** (Pure Direct Metal 4 end-to-end, including t

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 210
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193]
```

2026-12-14 14 → 2026-12-24 193（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dadcf9738c9f` · [字段定义](../../DATASET.md)*
