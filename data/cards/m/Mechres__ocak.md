# Mechres/ocak

⭐ 149 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**本地 LLM 推理引擎与兼容服务器：消费级 GPU 上运行 GGUF 模型**

用 Rust 从零实现的 LLM 推理引擎与 API 服务器，通过自研 Vulkan 计算内核在 GPU 上运行 GGUF 模型（可选 HIP 后端，x86-64 CPU 回退），不依赖 CUDA/ROCm/llama.cpp。提供 OpenAI 与 Anthropic 兼容 API、内置 Web UI、模型下载页、Prometheus 指标与持续批处理。原生支持 50 种模型架构（0.6B 到 95B），含推测解码与 KV 缓存量化以在 12 GB 显卡上运行大 MoE 模型并支持长上下文。提供 Linux/Windows 预编译二进制、Nix flake 与源码构建。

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

- 自研 130+ GLSL Vulkan 计算着色器，可选 HIP 后端与 CPU 回退
- 提供 OpenAI/Anthropic 兼容 API、工具调用、JSON 模式与 Web UI
- 原生支持 50 种架构，含推测解码（NextN MTP、DFlash、prompt-lookup）与 KV 缓存量化
- MoE 专家自动显存预算与溢出到主机内存，支持超显存模型

## 适用场景

- 在 AMD/NVIDIA/Intel 消费级显卡上本地运行 GGUF 模型
- 把本地模型接入 OpenAI 兼容客户端或编码 agent
- 在 12 GB 显存显卡上运行大于显存的 MoE 模型与长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L39: - **API server.** OpenAI chat / responses / completions / embeddings / audio, reranking, typed decisions (`/v1/syst

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 163
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135, 140, 147, 149]
```

2026-12-14 4 → 2026-12-31 149（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `36f679af695e` · [字段定义](../../DATASET.md)*
