# G0ldd1/ruby-gfx906

⭐ 105 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**在 AMD MI50/MI60 等gfx906显卡上运行 LLM 推理的引擎**

Ruby 是面向 AMD Instinct MI50、MI60、Radeon VII 与 Radeon Pro VII（gfx906）的推理引擎，使用自有 GPU 内核运行 Qwen、Muse Glimmer、Inkling 等 GGUF 文件，以单个 Docker 镜像分发。提供 OpenAI、Ollama 与 Anthropic 兼容 API，支持图像与视频输入、单卡最多 8 路并发会话、最长 262K（Qwen4-35B-A3B 可至 1M）上下文、tool calls 与结构化输出，并提供双卡拆分（row/tensor/layer）与 MTP 头加速。MIT 许可，单人维护项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有 gfx906 GPU 内核，运行 Qwen/Muse Glimmer/Inkling GGUF 文件
- 单 Docker 镜像，兼容 OpenAI、Ollama、Anthropic 三种 API
- 单卡最多 8 路并发会话，双卡 row/tensor/layer 拆分
- MTP 头加速与 `ruby pull` 自动选文件并预检显存

## 适用场景

- 手头有 MI50/Radeon VII 显卡想在本地跑 LLM
- 给 Open WebUI、SillyTavern、Claude Code 等接入本地推理后端
- 单卡同时服务多个聊天会话
- 在两张卡上拆分运行超出单卡显存的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Ruby** is an inference engine for the AMD Instinct MI50 and MI60, Radeon VII and Radeon Pro VII (gfx906). It runs
> L19: Inkling GGUF files with its own GPU kernels, and ships as a Docker image that speaks the OpenAI, Ollama and Anthrop
> L149: - **Your apps:** OpenAI, Ollama and Anthropic APIs, so Open WebUI, SillyTavern and Claude Code just connect

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 21 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 114
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70, 74, 81, 83, 85, 86, 91, 105]
```

2026-12-07 8 → 2026-12-30 105（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3fb0b0a371cf` · [字段定义](../../DATASET.md)*
