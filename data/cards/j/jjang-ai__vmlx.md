# jjang-ai/vmlx

⭐ 944 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 个人维护

**面向 Apple Silicon 的本地 LLM/VLM 自托管推理引擎与桌面应用**

vMLX 是运行在 Apple Silicon 上的自托管推理引擎：加载 MLX 格式的 LLM、VLM、图像生成/编辑、TTS/STT 模型，并暴露 OpenAI、Responses、Anthropic、Ollama 兼容的 HTTP API，宣称 100% 离线运行、无需云端 API key。关键机制包括连续批处理、前缀/分页 KV 缓存、KV 量化、投机解码、Metal 4 NAX 与 Metal 3 kernel、JANG 混合精度量化，以及跨多台 Mac 的流水线并行分布式推理。通过 PyPI 安装或下载 MLX Studio 桌面应用（DMG）；基准数据标注为 v1.6.99 在 M5 Max/M5 Ultra 机器上实测，依赖 macOS 与 Apple Silicon 硬件。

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

- 提供 OpenAI/Responses/Anthropic/Ollama 兼容 HTTP API，宣称 100% 离线
- 支持 LLM、VLM、MoE、混合 SSM、图像生成/编辑、TTS/STT 等模型类型
- 跨 2+ 台 Mac 的流水线并行分布式推理（TB5/以太网/WiFi/Tailscale）
- 5 层缓存架构：前缀缓存、分页 KV、KV 量化、SSD L2、Pure-SSD/RAM+SSD 模式

## 适用场景

- 在 Mac 上自托管 OpenAI 兼容 API 服务本地模型
- 单机内存不足时跨多台 Mac 分布式运行大模型
- 本地离线生成与编辑图像、语音合成与转录
- 通过 MLX Studio 桌面应用无需终端管理模型与服务

## 场景标签

`推理引擎` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  MLX Inference Engine &amp; Studio for Apple Silicon
> L5:  Self-hosted inference engine for LLMs, VLMs, multi-reference image generation/editing, and local video generation o
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `90451ff1c444` · [字段定义](../../DATASET.md)*
