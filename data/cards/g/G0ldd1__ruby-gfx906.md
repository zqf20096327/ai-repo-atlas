# G0ldd1/ruby-gfx906

⭐ 85 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD MI50/MI60 等 gfx906 GPU 的本地 LLM 推理引擎**

Ruby 是一个针对 AMD Instinct MI50/MI60、Radeon VII 与 Radeon Pro VII（gfx906）的推理引擎，使用自研 GPU kernel 运行 Qwen、Muse Glimmer、Inkling 等 GGUF 模型文件，以单个 Docker 镜像分发，暴露 OpenAI、Ollama 与 Anthropic 兼容 API。支持图像与视频输入、单卡最多 8 路并发会话、最长 262K（Qwen4 可达 1M）上下文、tool call 与结构化输出、嵌入与重排序，并提供双卡 row/tensor/layer split。面向持有 gfx906 显卡的用户在本地运行模型；CPU 侧代码来自内嵌的 llama.cpp。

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

- 自研 GPU kernel 运行 GGUF 文件，以单个 Docker 镜像分发
- 提供 OpenAI、Ollama 与 Anthropic 兼容 API，Open WebUI/SillyTavern/Claude Code 可直接连接
- 支持图像与视频输入、单卡最多 8 路并发会话与长上下文（至 1M）
- 双卡 row split、tensor split、layer split 三种拆分模式

## 适用场景

- 在 MI50/MI60 等 gfx906 显卡上本地运行大语言模型
- 用现有 OpenAI 兼容客户端接入本地推理服务
- 单卡同时服务多个聊天会话
- 两张 16GB 卡通过 layer split 运行较大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Ruby** is an inference engine for the AMD Instinct MI50 and MI60, Radeon VII and Radeon Pro VII (gfx906). It runs
> L19: Inkling GGUF files with its own GPU kernels, and ships as a Docker image that speaks the OpenAI, Ollama and Anthrop
> L153: - **Your apps:** OpenAI, Ollama and Anthropic APIs, so Open WebUI, SillyTavern and Claude Code just connect

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 18 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 92
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70, 74, 81, 83, 85]
```

2026-12-07 8 → 2026-12-26 85（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ae44c1291a39` · [字段定义](../../DATASET.md)*
