# zach0028/oxil

⭐ 301 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护 · 中文 README

**Apple Silicon 上的 Rust+Metal LLM/VLM 本地推理引擎**

OXIL 是面向 Apple Silicon（M1–M6）的低层 LLM/VLM 推理引擎，以纯 Rust 实现并自带 Direct Metal 4 内核，通过单二进制 oxil-server 提供 OpenAI 与 Anthropic SSE 兼容接口、连续批处理、会话热池与量化 CLI。README 声明其运行 Mistral 5 Nano 95B、Qwen4-35B、Qwen3-4B 等模型，含原生 Rust ASR 引擎用于音视频转写。限制：仅支持 Apple Silicon 平台，性能数据基于特定机型与 checkpoint。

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

- 纯 Rust + Direct Metal 4 内核，单二进制服务器（零 Python 依赖）
- 支持 OpenAI 与 Anthropic SSE 双协议及 B=1..32 连续批处理
- 内置 Metal 4 GPU 量化 CLI（oxil quantize）与基准提交（oxil bench --eval --share）
- 原生 Cohere Transcribe 2.0 Nano ASR，支持视频含音频与音频输入

## 适用场景

- 在 64GB Mac 上本地跑长上下文编码 Agent
- 为大模型提供 OpenAI/Anthropic 兼容的本地推理服务
- 48GB 内存 Mac 上运行 Mistral 5 Nano 95B 量化包
- 本地视频/音频转写与多模态分析

## 场景标签

`推理引擎` `模型量化` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L32: > **Current scope (`v0.2.0`)**: OXIL runs **`Mistral 5 Nano 95B-A7B`** (Pure Direct Metal 4 end-to-end, including t

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 329
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193, 275, 301]
```

2026-12-14 14 → 2026-12-26 301（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `cc88e3eca706` · [字段定义](../../DATASET.md)*
