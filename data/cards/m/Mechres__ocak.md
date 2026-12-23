# Mechres/ocak

⭐ 125 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Mechres/ocak) · 个人维护

**Rust 从零实现的 LLM 推理引擎，提供 OpenAI/Anthropic 兼容服务器**

Ocak 是用 Rust 从零实现的 LLM 推理引擎与 API 服务器：通过自带 Vulkan GLSL 计算内核（可选 HIP 后端、x86-64 CPU 回退）在 GPU 上运行 GGUF 模型，构建与运行不依赖 CUDA/ROCm/llama.cpp。支持 Llama/Qwen/Gemma/DeepSeek/gpt-oss 等多种架构与 24 种权重格式，提供 MTP/prompt-lookup 投机解码、量化 KV 缓存与 MoE 专家内存溢出机制，覆盖嵌入、音频转录、工具调用、流式输出。目标用户是在消费级 AMD GPU 上本地运行模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 100+ Vulkan GLSL 计算内核，构建运行无需 CUDA/ROCm/llama.cpp
- 提供 OpenAI 与 Anthropic 兼容 API（chat/embeddings/audio/工具调用/流式）
- 支持投机解码（MTP/DFlash/prompt-lookup）与量化 KV 缓存扩展长上下文
- MoE 专家可在 VRAM/GTT/主机内存自动分层放置

## 适用场景

- 在消费级 AMD GPU 上本地运行 GGUF 大模型
- 为 Open WebUI、Claude Code 等工具提供本地模型 API 后端
- 在 12 GB 显卡上运行超出显存容量的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L7: Open WebUI or Claude Code can use local models directly.
> L39: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages (with prompt-cache usage repor

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 137
    line [4, 16, 48, 102, 110, 122, 125]
```

2026-12-14 4 → 2026-12-23 125（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dbe122609520` · [字段定义](../../DATASET.md)*
