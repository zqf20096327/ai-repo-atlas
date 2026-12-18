# jjang-ai/vmlx

⭐ 941 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**Apple Silicon 本地 LLM/VLM/图像视频推理引擎与 Studio**

面向 Apple Silicon 的自托管推理引擎，运行 MLX 格式的 LLM、VLM、图像生成/编辑与本地视频生成模型，提供 OpenAI、Responses、Anthropic、Ollama 兼容的 HTTP API，100% 离线。支持 Metal 3/4 内核、JANG 混合精度量化、推测解码、分层 KV/磁盘前缀缓存，以及跨多台 Mac 的流水线并行分布式推理。可通过 pip/uv 安装为服务器，另提供带聊天界面的 macOS 桌面应用 MLX Studio（DMG 下载）。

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

- OpenAI/Responses/Anthropic/Ollama 四种兼容 API，无需云端 key
- Pure-SSD 前缀缓存：回合间 KV 驻留内存为 0 B
- 跨多台 Mac 的流水线并行分布式推理（TB5/以太网/WiFi）
- 图像生成/编辑、Kokoro TTS 与 Whisper STT 集成

## 适用场景

- 在 Mac 上离线运行 MLX 模型并接入 OpenAI SDK 工作流
- 单机内存放不下的大模型拆到多台 Mac 上跑
- 本地文生图/多参考图编辑与语音转写
- 搭建本地推理服务器管理多模型并发请求

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  MLX Inference Engine &amp; Studio for Apple Silicon
> L5:  Self-hosted inference engine for LLMs, VLMs, multi-reference image generation/editing, and local video generation o
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/vmlx 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 921 --> 941
    line [922, 923, 924, 925, 927, 928, 930, 929, 928, 929, 930, 933, 935, 936, 940]
```

2026-11-19 922 → 2026-12-18 940（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `416ccb0edccb` · [字段定义](../../DATASET.md)*
