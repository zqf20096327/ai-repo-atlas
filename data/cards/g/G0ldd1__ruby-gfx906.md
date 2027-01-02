# G0ldd1/ruby-gfx906

⭐ 115 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**在 AMD MI50/MI60 等 gfx906 显卡上本地运行 LLM 的推理引擎**

面向拥有 MI50、MI60、Radeon VII/Pro VII（gfx906）显卡的用户：以自带 GPU 内核运行 Qwen、Muse Glimmer、Inkling 等 GGUF 模型，支持文本、图片与视频输入，单卡最多 8 个并发会话，上下文最长 1M token，支持工具调用、结构化输出、嵌入与重排序。以约 2 GB 的 Docker 镜像分发，暴露 OpenAI、Ollama、Anthropic 和 Gemini 兼容 API；支持双卡行切分/张量切分/层切分与 LoRA 适配器。作者声明在 MI50 32 GB 上开发测试，MI60 与 Radeon VII 同芯片但未经本人测试。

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

- 自带 GPU 内核运行 GGUF 模型，支持 MTP 头与 DFlash-2 drafter 加速解码
- 单卡最多 8 个并发会话，长上下文至 262K/1M token
- 兼容 OpenAI、Ollama、Anthropic、Gemini 四种 API
- 双卡 row/tensor/layer split 与 LoRA 适配器加载

## 适用场景

- 在二手 MI50 上本地跑 Qwen 大模型做日常对话
- 给 Open WebUI、SillyTavern、Claude Code 等客户端提供本地 OpenAI 兼容后端
- 双卡环境下分层切分运行单卡装不下的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Ruby** is an inference engine for the AMD Instinct MI50 and MI60, Radeon VII and Radeon Pro VII (gfx906). It runs
> L19: Nemotron Cascade and Inkling GGUF files with its own GPU kernels, and ships as a Docker image that speaks the OpenA
> L169: - **Your apps:** OpenAI, Ollama, Anthropic and Gemini APIs, so Open WebUI, SillyTavern, Codex and Claude Code conn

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `30bf73d3ba80` · [字段定义](../../DATASET.md)*
