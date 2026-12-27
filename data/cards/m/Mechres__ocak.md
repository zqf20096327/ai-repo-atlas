# Mechres/ocak

⭐ 140 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**为消费级 GPU 用户从零实现的 Rust LLM 推理引擎与 API 服务器**

以 Rust 从零编写的 LLM 推理引擎与 API 服务器，通过自研 GLSL/Vulkan 计算着色器在 GPU 上运行 GGUF 模型，无需 CUDA/ROCm/llama.cpp，另提供可选 HIP 后端与 x86-64 CPU 回退。对外提供 OpenAI 与 Anthropic 兼容 API，支持投机解码（MTP、DFlash、prompt-lookup）、KV 缓存量化、连续批处理、Prometheus 指标、内置 Web UI 与模型下载。面向在消费级 AMD/NVIDIA 显卡上本地运行 1.7B–95B 参数模型的用户，提供预编译二进制与源码构建两种方式。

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

- 自研 130+ GLSL 计算着色器驱动 Vulkan，无需 CUDA/ROCm/llama.cpp 构建
- OpenAI/Anthropic 兼容 API 与 Claude Code/OpenCode 等客户端的 connect 配置写入
- 支持 43 种模型架构、24 种权重量化格式，含图像/音频输入
- 投机解码与 KV 缓存量化（hq4/hk8v4/hk4v2）支持 12 GB 显卡上的长上下文

## 适用场景

- 在消费级 AMD 显卡上本地运行 MoE 大模型并提供 API 服务
- 为 Claude Code 等编码 agent 接入本地模型
- 在低显存显卡上运行超出显存容量的混合专家模型
- 替代云端 API 在本地部署 Whisper 语音转写与多模态输入

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L40: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages (with prompt-cache usage repor

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 148
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135]
```

2026-12-14 4 → 2026-12-27 135（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dbbf26845a53` · [字段定义](../../DATASET.md)*
