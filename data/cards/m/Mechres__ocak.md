# Mechres/ocak

⭐ 110 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Mechres/ocak) · 个人维护

**Rust 从零实现的本地 LLM 推理引擎与 API 服务器，跑 GGUF 模型**

以 Rust 编写的 LLM 推理引擎与 API 服务器，通过自研 Vulkan 计算 shader 在 GPU 上运行 GGUF 模型，无需 CUDA/ROCm/llama.cpp 即可构建运行，另有可选 HIP 后端与 x86-64 CPU 回退。提供 OpenAI 与 Anthropic 兼容 API、Web UI、工具调用、连续批处理与 Prometheus 指标。在消费级 AMD GPU（RX 6700 XT 12 GB）上开发调优，并已在 RDNA3 与部分 NVIDIA 卡上验证；支持 1.7B 至 95B 参数模型，含投机解码、页式 8-bit KV 缓存与 MoE 专家显存预算等机制。提供 Linux/Windows 预编译二进制或从源码构建。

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

- 100+ 自研 GLSL 计算 shader，经 Vulkan 运行，无需 CUDA/ROCm 构建
- 提供 OpenAI chat/embeddings/audio 与 Anthropic Messages 兼容 API，支持工具调用与 JSON mode
- 投机解码（NextN MTP）与长上下文：12 GB 卡最高 531k token（Q8 KV）
- 内置 Web UI：聊天、图像/音频/文档附件、模型下载页与 GPU 仪表盘

## 适用场景

- 在消费级 AMD GPU 上本地运行 GGUF 模型
- 为 OpenAI 兼容客户端（Open WebUI、Claude Code 等）提供本地模型端点
- 低显存下运行超出 VRAM 的 MoE 大模型并处理长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L4: scratch in Rust. It runs GGUF models on the GPU through its own **Vulkan compute** kernels — no
> L40: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages, streaming, document attachmen

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 120
    line [4, 16, 48, 102, 110]
```

2026-12-14 4 → 2026-12-21 110（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f652eb33e8a4` · [字段定义](../../DATASET.md)*
