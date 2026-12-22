# Mechres/ocak

⭐ 122 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Mechres/ocak) · 个人维护

**为消费级 AMD GPU 用户从零实现的 Rust LLM 推理引擎与 API 服务器**

用 Rust 从零编写的 LLM 推理引擎和 API 服务器，通过自研 Vulkan 计算内核（含可选 HIP 后端与 CPU 回退）在 GPU 上运行 GGUF 模型，构建与运行不依赖 CUDA/ROCm/llama.cpp。提供 OpenAI 与 Anthropic 兼容 API、内置 Web UI、文档附件解析、tool calling、连续批处理与 Prometheus 指标；支持 MoE 专家显存+主机内存自动分配、MTP 投机解码与长上下文。开发调试基于消费级 AMD 桌面平台。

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

- 100+ GLSL 计算着色器驱动的自研 Vulkan 内核，构建运行无需 CUDA/ROCm/llama.cpp
- OpenAI/Anthropic 兼容 API，含 embeddings、audio、tool calling、JSON mode、连续批处理
- MoE 专家 VRAM+主机内存自动预算分配，12 GB 显卡可运行 95B MoE 模型
- 原生 NextN MTP 投机解码、8-bit 分页 KV cache 与 radix-tree 前缀复用

## 适用场景

- 在消费级 AMD 显卡上本地运行 GGUF 大模型
- 给 OpenAI/Anthropic 兼容客户端（如 Open WebUI、Claude Code）提供本地模型后端
- 小显存设备上运行超出显存容量的 MoE 模型
- 本地部署语音转文字（Qwen3-ASR）与图文多模态模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L40: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages, streaming, document attachmen

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 133
    line [4, 16, 48, 102, 110, 122]
```

2026-12-14 4 → 2026-12-22 122（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4429a50f1ea1` · [字段定义](../../DATASET.md)*
