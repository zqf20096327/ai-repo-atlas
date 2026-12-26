# Mechres/ocak

⭐ 135 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**Rust 从零实现的 LLM 推理引擎与 OpenAI/Anthropic 兼容服务器**

以 Rust 从零编写的 LLM 推理引擎与 API 服务器：通过自研 GLSL/Vulkan 计算内核在 GPU 上运行 GGUF 模型，无需 CUDA/ROCm 或 llama.cpp，另提供可选 HIP 后端与 x86-64 CPU 回退。支持 43 种模型架构（含 MoE、混合架构、图像/音频输入）、多种推测解码与 KV 缓存量化方案，服务器暴露 OpenAI 与 Anthropic 兼容 API，内置 Web UI、Prometheus 指标与 Hugging Face 模型下载。在消费级 AMD/NVIDIA/Intel GPU 上验证运行。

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

- 130+ 自研 GLSL 计算着色器经 Vulkan 驱动，无需 CUDA/ROCm 构建
- OpenAI 与 Anthropic 兼容 API（含 embeddings/audio/tool calling/Prometheus）
- 43 种架构、24 种权重量化格式，MoE 专家可溢出至主机内存
- 推测解码（MTP、DFlash、prompt-lookup）与长上下文 KV 量化

## 适用场景

- 在消费级 AMD GPU 上本地运行大参数 MoE 模型
- 为 Claude Code/OpenCode 等编码 Agent 接入本地模型
- 通过 OpenAI 兼容 API 把本地 GGUF 模型接入现有工具链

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `831c219fbe74` · [字段定义](../../DATASET.md)*
