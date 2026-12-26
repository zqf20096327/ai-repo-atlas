# Mechres/ocak

⭐ 133 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**Rust 自研 LLM 推理引擎与 API 服务器，本地 GPU 运行 GGUF 模型**

用 Rust 从零实现的 LLM 推理引擎与 API 服务器，通过自研 Vulkan 计算内核（130+ GLSL shader）在消费级 GPU 上运行 GGUF 模型，另提供可选 HIP 后端与 x86-64 CPU 回退，构建与运行不依赖 CUDA/ROCm/llama.cpp。提供 OpenAI 与 Anthropic 兼容 API、内置 Web UI、投机解码、长上下文 KV 量化与闲置卸载省电。在消费级 AMD/NVIDIA/Intel GPU 上有验证记录，Linux/Windows 提供预编译安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Vulkan GPU 内核，构建运行无需 CUDA/ROCm/llama.cpp
- OpenAI/Anthropic 兼容 API，支持工具调用、JSON 模式、连续批处理
- 投机解码（MTP、DFlash、prompt lookup）与多种 KV 缓存量化
- 内置 Web UI 与 Hugging Face GGUF 模型下载页面

## 适用场景

- 在消费级 AMD/NVIDIA GPU 上本地运行 GGUF 模型并提供 API 服务
- 为 Claude Code/OpenCode 等编程代理接入本地模型
- 在 12 GB 显存上运行超出显存容量的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L40: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages (with prompt-cache usage repor

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 145
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133]
```

2026-12-14 4 → 2026-12-26 133（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f4d0cea1527a` · [字段定义](../../DATASET.md)*
