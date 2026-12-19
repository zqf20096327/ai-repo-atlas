# Mechres/ocak

⭐ 102 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Mechres/ocak) · 个人维护

**Rust 从零实现的 LLM 推理引擎，兼容 OpenAI/Anthropic API**

用 Rust 从零编写的 LLM 推理引擎与 API 服务器：通过自研 Vulkan 计算内核（可选 HIP 后端、CPU 回退）运行 GGUF 模型，不依赖 CUDA、ROCm 或 llama.cpp 构建。提供 OpenAI 与 Anthropic 兼容 API、内置 Web UI、工具调用、连续批处理、Prometheus 指标，支持推测解码与长上下文（12 GB 卡最高 531k KV 上下文）。面向消费级 AMD GPU 开发调优，也在 NVIDIA 卡与 Windows 上验证过。MIT 许可。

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

- 自研 100+ GLSL Vulkan 计算着色器（int8 矩阵乘、flash attention、MoE dispatch）
- 原生 NextN MTP 推测解码，声称无损
- OpenAI/Anthropic 兼容 API，含工具调用、JSON mode、PDF/Office 文档附件
- 支持 Llama/Qwen/GLM/Gemma/Mistral 等 20+ 架构与 23 种权重量化格式

## 适用场景

- 在消费级 AMD GPU 上本地运行 GGUF 大模型
- 为 OpenAI 兼容客户端（Open WebUI、Claude Code）提供本地模型服务
- 在 12 GB 显存上运行超出显存的 MoE 模型
- 本地语音转文字（Qwen3-ASR）与图像/音频输入推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L42:  up to 8 requests, Prometheus metrics, a web dashboard and a terminal monitor.

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 52
    line [4, 16, 48]
```

2026-12-14 4 → 2026-12-19 48（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `00d433b65732` · [字段定义](../../DATASET.md)*
