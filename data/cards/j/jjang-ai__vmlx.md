# jjang-ai/vmlx

⭐ 930 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**Apple Silicon 上的自托管 MLX 推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Apple Silicon 的自托管推理服务器，运行 MLX 格式的 LLM、VLM 与图像生成/编辑、TTS/STT、嵌入与重排序模型，模型可指向 HuggingFace 仓库或本地路径。提供 OpenAI、Anthropic、Ollama 三种兼容线格式的 HTTP API，内置连续批处理、前缀/分页 KV 缓存、KV 缓存量化、投机解码等推理引擎特性，并支持跨多台 Mac 的流水线并行分布式推理。随附 PyPI 包与 macOS 桌面应用 MLX Studio；运行不依赖第三方 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI + Anthropic + Ollama 线格式的 HTTP API，无需第三方 API key
- 推理引擎含连续批处理、前缀/分页 KV 缓存、KV 量化、投机与 Prompt Lookup 解码
- 跨多台 Mac 的流水线并行分布式推理（TB5/以太网/WiFi/Tailscale）
- 桌面应用 MLX Studio：聊天、服务器管理、图像生成、模型转换与诊断

## 适用场景

- 在 Mac 上本地运行 MLX 模型并暴露 OpenAI/Anthropic 兼容 API
- 用 Ollama CLI 或 OpenAI SDK 接入本地自托管模型
- 单台 Mac 显存不够时跨多台 Mac 分层运行大模型
- 本地生成与编辑图像、运行 TTS/STT/嵌入/重排序

## 场景标签

`推理引擎` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Self-hosted inference server for LLMs, VLMs, and image generation on Apple Silicon.
> L6:  OpenAI + Anthropic + Ollama compatible HTTP API. Self-hosted; no third-party API keys required.
> L63: The vMLX inference server is now running at `http://0.0.0.0:8000` with an OpenAI + Anthropic compatible API. Works 

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/vmlx 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 911 --> 931
    line [912, 914, 916, 918, 919, 922, 923, 924, 925, 927, 928, 930, 929, 928, 929, 930, 930]
```

2026-11-08 912 → 2026-12-08 930（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `115f30546281` · [字段定义](../../DATASET.md)*
