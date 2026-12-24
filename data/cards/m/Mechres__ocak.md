# Mechres/ocak

⭐ 127 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**Rust 从零实现的 LLM 推理引擎与 OpenAI/Anthropic 兼容服务器**

以 Rust 从零编写的 LLM 推理引擎与 API 服务器，通过自研 Vulkan 计算内核（可选 HIP 后端、x86-64 CPU 回退）在消费级 GPU 上运行 GGUF 模型，构建与运行均不依赖 CUDA/ROCm/llama.cpp。提供 OpenAI 与 Anthropic 兼容 API、流式输出、工具调用、JSON 模式、最多 8 请求连续批处理、Prometheus 指标、内置 Web UI（聊天/附件/Hugging Face GGUF 下载页）以及投机解码、KV 量化与 MoE 专家显存预算等机制。在 AMD/Intel/NVIDIA 多款显卡与 Linux/Windows 上有验证记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 130+ 自研 GLSL 计算着色器经 Vulkan 运行，无需 CUDA/ROCm 构建
- 支持 Llama/Qwen/Gemma/DeepSeek/gpt-oss 等 20+ 架构 GGUF 模型与 24 种权重量化格式
- 投机解码（MTP/DFlash/prompt-lookup）与分页 KV 量化支持 12 GB 卡上 531k token 上下文
- OpenAI/Anthropic 兼容 API、Web UI、Prometheus 指标与空闲模型自动卸载

## 适用场景

- 在消费级 AMD/NVIDIA 显卡上本地运行大参数 MoE 模型
- 用 OpenAI SDK、Open WebUI 或 Claude Code 等工具接入本地模型
- 小显存显卡上跑长上下文对话与文档问答
- 为本地模型提供兼容 OpenAI/Anthropic 的 API 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L42:  up to 8 requests, Prometheus metrics, a web dashboard and a terminal monitor.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4260235194c9` · [字段定义](../../DATASET.md)*
