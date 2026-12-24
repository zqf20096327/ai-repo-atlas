# jjang-ai/vmlx

⭐ 944 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**Apple Silicon 本地推理引擎，提供 OpenAI/Anthropic 兼容 API 与桌面端**

面向 Apple Silicon 的自托管推理引擎与 MLX Studio 桌面应用：运行 MLX 格式的 LLM、VLM、图像生成/编辑、TTS/STT 与本地视频生成，暴露 OpenAI、Responses、Anthropic、Ollama 兼容的 HTTP API，100% 离线无需云端 key。关键机制包括连续批处理、前缀/分页 KV 缓存、Pure-SSD 或 RAM+SSD 缓存、投机解码、多 Mac 流水线并行分布式推理，以及 JANG 混合精度量化。支持从 PyPI 安装服务端或下载 DMG 桌面应用。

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

- OpenAI/Responses/Anthropic/Ollama 兼容 API，完全离线运行
- 5 层缓存架构：前缀缓存、分页 KV、q4/q8 KV 量化、SSD L2、Pure-SSD 模式
- 多 Mac 流水线并行分布式推理（Thunderbolt 5/以太网/WiFi/Tailscale）
- 文本/视觉/全模态/图像生成/TTS/STT 多类模型支持

## 适用场景

- 在 Mac 上离线自托管 LLM 推理服务并通过兼容 API 接入现有 SDK
- 用 MLX Studio 桌面端进行聊天、模型管理与图像生成
- 单机内存放不下的大模型拆分到多台 Mac 运行
- 本地批量文本生成、转写与图像编辑流水线

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L3:  MLX Inference Engine &amp; Studio for Apple Silicon
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.
> L83: The vMLX inference server is now running at `http://0.0.0.0:8000` with an OpenAI + Anthropic compatible API. Works 

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/vmlx 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 924 --> 945
    line [925, 927, 928, 930, 929, 928, 929, 930, 933, 935, 936, 940, 941, 943, 944, 944]
```

2026-11-25 925 → 2026-12-24 944（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `bc17d8de481b` · [字段定义](../../DATASET.md)*
