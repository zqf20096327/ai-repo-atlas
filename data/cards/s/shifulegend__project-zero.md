# shifulegend/project-zero

⭐ 62 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/shifulegend/project-zero) · [官网](https://github.com/shifulegend/project-zero/discussions) · 个人维护

**纯 C 编写的 CPU LLM 推理引擎，无需 GPU 与 Python**

从零用 C 编写的 CPU 端 LLM 推理引擎，单个二进制（pz），无 GPU、无 Python、无第三方库。支持三值模型（BitNet b1.58、Falcon3-1.58bit、Ternary-Bonsai）、MoE 模型（DeepSeek-V2、Qwen3-MoE）及普通 GGUF 模型，内置 OpenAI 兼容 API 与网页聊天。功能含投机解码、LoRA、图像输入、RAG 内存、KV cache 离线与多机分层。Linux x86-64 一键安装脚本，源码构建需 GCC/Clang 与 make；GGUF 模型要求 AVX2 以上 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无第三方依赖，启动时自动选择 SIMD 路径（AVX-512 VNNI 至 scalar）
- OpenAI 兼容 API 与内置 web chat，支持流式、取消、/metrics 与并行服务
- 支持三值模型、MoE 与 GGUF，含 LoRA、视觉输入、RAG 内存与工具调用 agent
- 内置精度自检（--self-check）与量化输出层困惑度回退机制

## 适用场景

- 在无 GPU 的 x86 服务器上部署和运行小型 LLM
- 通过 OpenAI 兼容 API 向多个用户提供本地推理服务
- 在多台机器间拆分模型层运行大模型
- 对三值/量化模型做 CPU 推理基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: An LLM inference engine for CPUs, written from scratch in C. One binary (`pz`), no GPU, no Python,
> L8: mixture-of-experts models (DeepSeek-V2, Qwen3-MoE) and ordinary GGUF models, and serves them over an
> L9: OpenAI-compatible API with a built-in web chat.

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/project-zero 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-18"]
    y-axis "stars" 56 --> 63
    line [57, 58, 59, 61, 62]
```

2026-11-19 57 → 2026-12-18 62（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `220312818ab3` · [字段定义](../../DATASET.md)*
