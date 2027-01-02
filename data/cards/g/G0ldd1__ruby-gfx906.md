# G0ldd1/ruby-gfx906

⭐ 117 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD MI50/MI60/Radeon VII (gfx906) 的本地 LLM 推理引擎**

针对 AMD gfx906 系列 GPU（MI50、MI60、Radeon VII、Radeon Pro VII）的 GGUF 模型推理引擎，自带 GPU 内核，以 Docker 镜像分发，提供 OpenAI、Ollama、Anthropic、Gemini 四种 API 兼容接口，支持图像/视频输入、单卡最多 8 路并发聊天、最长 262K 上下文（Qwen4 可到 1M）、tool calls 与结构化输出、LoRA 适配器加载。README 给出与上游 llama.cpp 的速度对比数据及双卡分割策略；引擎部分支持用户替换为自研实现。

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

- 兼容 OpenAI、Ollama、Anthropic、Gemini 四种 API，Open WebUI/SillyTavern/Claude Code 等客户端可直接连接
- 支持 MTP/DFlash-2 投机解码、图像与视频输入、单卡最多 8 路并发聊天
- 支持双卡 row/tensor/layer 分割与每卡副本策略
- 提供 Bring-your-own-engine 机制：可替换底层引擎，保留 API、tool calls 与流式输出

## 适用场景

- 在闲置的 MI50/MI60/Radeon VII 上跑本地 GGUF 模型推理
- 用 OpenAI 兼容接口接入现有前端与编码 agent 工具
- 双卡环境下运行超出单卡显存的模型或提升并发吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Ruby** is an inference engine for the AMD Instinct MI50 and MI60, Radeon VII and Radeon Pro VII (gfx906). It runs
> L19: Nemotron Cascade, Inkling and Gemma 4 GGUF files with its own GPU kernels, and ships as a Docker image that speaks 
> L181: - **Your apps:** OpenAI, Ollama, Anthropic and Gemini APIs, so Open WebUI, SillyTavern, Codex and Claude Code conn

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 125
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70, 74, 81, 83, 85, 86, 91, 105, 110, 115, 115]
```

2026-12-07 8 → 2027-01-02 115（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6614ccdb74b7` · [字段定义](../../DATASET.md)*
