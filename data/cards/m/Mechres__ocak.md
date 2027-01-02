# Mechres/ocak

⭐ 150 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**本地 LLM 推理引擎与 API 服务器，让消费级 GPU 跑 GGUF 模型**

用 Rust 从零编写的 LLM 推理引擎与 API 服务器：通过自研 Vulkan 计算内核在 GPU 上运行 GGUF 模型（可选 HIP 后端、x86-64 CPU 回退），无需 CUDA/ROCm/llama.cpp 即可构建运行。提供 OpenAI 与 Anthropic 兼容 API、内置 Web UI 与终端监控，支持 50 种模型架构、投机解码、KV 量化长上下文、连续批处理与 Prometheus 指标。面向在 AMD/NVIDIA/Intel 消费显卡上本地运行模型者；预编译二进制只需 Vulkan 1.3 驱动，源码构建需 Rust 与 glslc。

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

- 自研 130+ GLSL 计算着色器，经 Vulkan 驱动，无需 CUDA/ROCm/llama.cpp
- 提供 OpenAI 与 Anthropic 兼容 API（chat/completions/embeddings/audio、reranking、工具调用、JSON 模式）
- 原生 MTP/DFlash/DSpark/prompt-lookup 等投机解码路径，声明全部无损
- 8 位/4 位 KV 缓存量化、radix-tree 前缀复用与 MoE 专家显存预算分配

## 适用场景

- 在 AMD 显卡上本地运行 GGUF 模型并暴露 OpenAI 兼容接口
- 让 Claude Code、OpenCode 等编码代理指向本地模型
- 在 12 GB 显存卡上跑超过显存容量的 MoE 模型与长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L7: Open WebUI or Claude Code can use local models directly.
> L39: - **API server.** OpenAI chat / responses / completions / embeddings / audio, reranking, typed decisions (`/v1/syst

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 163
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135, 140, 147, 149, 149]
```

2026-12-14 4 → 2027-01-02 149（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b81f6cfcc204` · [字段定义](../../DATASET.md)*
