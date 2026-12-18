# jjang-ai/vmlx

⭐ 940 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/jjang-ai/vmlx) · [官网](https://vmlx.net) · 组织维护

**Apple Silicon 本地推理引擎，兼容多种 API 格式运行 MLX 模型**

面向 Apple Silicon 的自托管推理引擎：加载 MLX 格式的 LLM/VLM、图像生成/编辑与本地视频生成模型，提供 OpenAI、Responses、Anthropic、Ollama 兼容的 HTTP API，100% 离线运行。内建连续批处理、多级 KV/磁盘缓存、投机解码、跨 Mac 分布式流水线并行与工具调用/推理解析器；另提供 MLX Studio 桌面应用（聊天 UI、模型管理、API 网关）。仅支持 M1–M5 的 Mac，依赖 Python/uv 安装。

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
- 跨多台 Mac 的流水线并行分布式推理（TB5/以太网/WiFi/Tailscale）
- 5 层缓存架构：prefix cache、paged KV、KV 量化、SSD 持久缓存
- 文本/视觉/音频/图像生成/视频生成多模态端点

## 适用场景

- 在 Mac 上离线运行 LLM 并用现有 OpenAI/Anthropic SDK 客户端调用
- 单台 Mac 内存不够时用多台 Mac 分层加载大模型
- 本地生成与编辑图像、生成视频与语音（TTS/STT）
- 通过一个网关端口同时管理多个已加载模型

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Self-hosted inference engine for LLMs, VLMs, multi-reference image generation/editing, and local video generation o
> L6:  OpenAI, Responses, Anthropic, and Ollama compatible HTTP APIs — 100% offline, no cloud API keys required.
> L233: The desktop app runs an **API Gateway** on a single port (default `8080`) that routes requests to all loaded model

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `02846cf4c587` · [字段定义](../../DATASET.md)*
