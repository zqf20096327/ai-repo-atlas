# jjang-ai/vmlx

⭐ 941 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**Apple Silicon 本地 LLM/VLM/图像生成推理服务器与桌面应用**

面向 Apple Silicon 的自托管推理引擎：运行 MLX 格式的 LLM、VLM、图像生成/编辑、TTS/STT 与视频生成，完全离线。提供 OpenAI、Responses、Anthropic、Ollama 兼容 HTTP API，可被现有 SDK 直接调用。关键机制包括连续批处理、前缀/分页 KV 缓存（含纯 SSD 模式）、投机解码、JANG 混合精度量化，以及跨多台 Mac 的流水线并行分布式推理。macOS 14+ 上裸 pip 受系统限制，需用 uv/pipx/venv 安装；另提供免终端的原生 macOS 桌面应用 MLX Studio。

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

- OpenAI/Responses/Anthropic/Ollama 兼容 API，100% 离线
- 纯 SSD 与 RAM+SSD 前缀缓存、KV 量化、投机解码
- 跨 Mac 分布式推理（Thunderbolt 5/以太网/WiFi/Tailscale）
- 桌面应用 MLX Studio（DMG）与 CLI 双形态

## 适用场景

- 在 Mac 上离线自托管 LLM 并用现有 OpenAI/Anthropic SDK 调用
- 单机内存装不下的大模型拆到多台 Mac 上流水线运行
- 本地生成与编辑图像、TTS/STT 而不依赖云 API

## 场景标签

`图像生成` `语音合成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5:  Self-hosted inference engine for LLMs, VLMs, multi-reference image generation/editing, and local video generation o
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.
> L118: vMLX runs any MLX model. Point it at a HuggingFace repo or local path and go.

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/vmlx 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 922 --> 942
    line [923, 924, 925, 927, 928, 930, 929, 928, 929, 930, 933, 935, 936, 940, 941]
```

2026-11-20 923 → 2026-12-19 941（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ec2ae98b6a99` · [字段定义](../../DATASET.md)*
