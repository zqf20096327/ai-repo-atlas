# Mechres/ocak

⭐ 149 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**消费级 GPU 上从零实现的 Rust LLM 推理引擎与 API 服务器**

用 Rust 从零编写的 GGUF 模型推理引擎与 API 服务器：通过自带 Vulkan 计算内核（130+ GLSL shader）在 GPU 上运行模型，提供可选 HIP 后端与 x86-64 CPU 回退，构建与运行不依赖 CUDA/ROCm/llama.cpp。对外提供 OpenAI 与 Anthropic 兼容 API，支持投机解码、KV 量化长上下文、MoE 专家显存预算、连续批处理、内置 Web UI 与模型下载。支持 50 种架构、0.6B 到 95B 模型，覆盖 Linux/Windows，AMD/NVIDIA/Intel 普通显卡可运行，Codex 所需的 Responses API 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 Vulkan 计算内核，无需 CUDA/ROCm/llama.cpp 构建或运行
- 提供 OpenAI/Anthropic 兼容 API，含流式、工具调用、JSON 模式与 Prometheus 指标
- 支持投机解码（MTP 草稿头、DFlash、prompt-lookup）与最长 531k KV 上下文
- 50 种模型架构，支持图像/音频输入与语音输出

## 适用场景

- 在 AMD/NVIDIA/Intel 消费级显卡上本地运行 GGUF 模型
- 为 Claude Code、OpenCode 等编码 agent 接入本地模型
- 通过 OpenAI 兼容端点给 Open WebUI 等客户端提供本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L39: - **API server.** OpenAI chat / responses / completions / embeddings / audio, reranking, typed decisions (`/v1/syst

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 163
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135, 140, 147, 149, 149]
```

2026-12-14 4 → 2027-01-01 149（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dd86e79ff69b` · [字段定义](../../DATASET.md)*
