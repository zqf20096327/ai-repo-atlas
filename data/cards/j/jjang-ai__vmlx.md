# jjang-ai/vmlx

⭐ 944 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**Apple Silicon 本地 LLM/VLM 推理引擎与 OpenAI 兼容服务器**

面向 Apple Silicon 的自托管推理引擎与桌面应用（MLX Studio）：运行 MLX 格式的 LLM、VLM、图像生成/编辑、TTS/STT 与本地视频生成，提供 OpenAI、Responses、Anthropic、Ollama 兼容的 HTTP API，100% 离线运行、无需云端 API key。关键机制包括连续批处理、分页 KV 缓存与量化、Pure-SSD 前缀缓存、投机解码、JANG 混合精度量化，以及跨多台 Mac 的流水线并行分布式推理。支持 PyPI 安装或 DMG 桌面应用；仅支持 Apple Silicon M1-M5，macOS 14+ 需用 uv/pipx/venv 安装。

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

- OpenAI、Responses、Anthropic、Ollama 兼容 API，100% 离线运行
- KV 缓存量化、Pure-SSD/Linear RAM+SSD 前缀缓存与投机解码
- 跨 2+ 台 Mac 的流水线并行分布式推理（TB5/以太网/WiFi/Tailscale）
- 支持文本 LLM、VLM、MoE、混合 SSM、图像生成与 Kokoro TTS/Whisper STT

## 适用场景

- 在 MacBook 上离线运行本地模型并提供 OpenAI 兼容接口
- 单机内存放不下的模型拆分到多台 Mac 上跑推理
- 本地生成与编辑图像、TTS/STT 而不依赖云端服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Self-hosted inference engine for LLMs, VLMs, multi-reference image generation/editing, and local video generation o
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.
> L83: The vMLX inference server is now running at `http://0.0.0.0:8000` with an OpenAI + Anthropic compatible API. Works 

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/vmlx 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 926 --> 945
    line [927, 928, 930, 929, 928, 929, 930, 933, 935, 936, 940, 941, 943, 944, 944]
```

2026-11-27 927 → 2026-12-26 944（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `07a0a7a3db41` · [字段定义](../../DATASET.md)*
