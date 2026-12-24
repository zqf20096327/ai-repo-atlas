# Mechres/ocak

⭐ 127 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**给消费级 GPU 用户的本地 LLM 推理引擎与 API 服务器**

用 Rust 从零实现的 LLM 推理引擎与 API 服务器：通过自研 Vulkan 计算内核（可选 HIP 后端、x86-64 CPU 回退）在 GPU 上运行 GGUF 模型，无需 CUDA/ROCm/llama.cpp。提供 OpenAI 与 Anthropic 兼容 API（chat/completions/embeddings/audio、tool calling、流式输出）、内置 Web UI（聊天、模型下载、GPU 监控）、投机解码、KV 量化与长上下文管理。针对消费级 AMD GPU（RX 6700 XT）开发调优，也在 RDNA3 与 NVIDIA 卡上验证。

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

- 100+ 自研 GLSL 计算着色器，经 Vulkan 驱动，不依赖 CUDA/ROCm/llama.cpp
- 提供 OpenAI 与 Anthropic 兼容 API，支持 tool calling、JSON mode、连续批处理
- 投机解码（原生 MTP、DFlash、prompt-lookup）与多级 KV cache 量化
- 支持 MoE 专家分层放置于 VRAM/GTT/主机内存，12 GB 卡可运行 30-95B 模型

## 适用场景

- 在没有 CUDA 的消费级 AMD 显卡上本地运行 GGUF 大模型
- 给 OpenAI SDK、Open WebUI、Claude Code 等工具接本地模型后端
- 在 12 GB 显存上跑超显存的 MoE 模型与 50 万级长上下文
- 本地部署语音识别（Qwen3-ASR）与图像输入多模态模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L7: Open WebUI or Claude Code can use local models directly.
> L39: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages (with prompt-cache usage repor

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 139
    line [4, 16, 48, 102, 110, 122, 125, 127]
```

2026-12-14 4 → 2026-12-24 127（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0da556b860fa` · [字段定义](../../DATASET.md)*
