# Mechres/ocak

⭐ 147 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**Rust 编写的本地 LLM 推理引擎与 OpenAI/Anthropic 兼容服务器**

从零以 Rust 实现的 LLM 推理引擎和 API 服务器：通过自研 Vulkan 计算着色器（130+ GLSL）在 GPU 上运行 GGUF 模型，无需 CUDA/ROCm/llama.cpp，另有可选 HIP 后端与 x86-64 CPU 回退。支持 44 种模型架构（含 MoE、混合架构）、多种投机解码策略、长上下文 KV 量化与专家显存预算，可在超显存的 MoE 模型上运行。对外提供 OpenAI/Anthropic 兼容 API、Web UI、下载页与 Prometheus 指标。提供 Linux/Windows 预编译二进制一键安装脚本，或从源码构建（需 Rust 与 Vulkan 1.3 驱动）。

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

- 自研 130+ GLSL Vulkan 计算着色器，无 CUDA/ROCm/llama.cpp 依赖
- OpenAI 与 Anthropic 兼容 API（chat/completions/embeddings/audio、工具调用、流式）
- 44 种模型架构，支持 MoE 专家自动显存预算与主机内存溢出
- 多种无损投机解码（MTP、DFlash、prompt-lookup）与 KV 量化长上下文

## 适用场景

- 在消费级 AMD GPU 上本地运行 GGUF 模型
- 为 Claude Code/OpenCode 等编码 agent 提供本地模型端点
- 通过内置 Web UI 聊天并从 Hugging Face 下载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L40: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages (with prompt-cache usage repor

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 161
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135, 140, 147]
```

2026-12-14 4 → 2026-12-30 147（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9de185dfd9b9` · [字段定义](../../DATASET.md)*
