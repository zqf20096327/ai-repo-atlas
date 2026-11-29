# shifulegend/project-zero

⭐ 58 · C · MIT · 推送 2026-11-25 · [GitHub](https://github.com/shifulegend/project-zero) · [官网](https://github.com/shifulegend/project-zero/discussions) · 个人维护

**CPU 端 LLM 推理引擎：无 GPU 单二进制运行三值/MoE/GGUF 模型**

用 C99 从零编写的 CPU LLM 推理引擎，产出单个二进制 pz，不依赖 GPU、Python 或第三方库。支持三值模型（BitNet b1.58、Falcon3-1.58bit、Ternary-Bonsai）、MoE 模型（DeepSeek-V2、Qwen3-MoE）与普通 GGUF 模型，内置 OpenAI 兼容 API 与网页聊天。启动时自动选择 SIMD 路径（AVX-512 VNNI 至标量/NEON），带自检精度探针与量化回退。README 同时给出与 llama.cpp、bitnet.cpp 的基准对比及若干已知短板（如稠密模型 Q4_K 较慢）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无 GPU/Python/第三方库的 CPU 推理
- 支持三值、MoE 与 GGUF 模型及 OpenAI 兼容 API 与 Web chat
- 启动时自动挑选 SIMD 内核路径并支持首跑校准
- 投机解码、LoRA、视觉输入、RAG 记忆、KV cache 量化与跨机分层

## 适用场景

- 在无 GPU 的 x86 服务器上本地运行小中型 LLM
- 以 OpenAI 兼容 API 向多个用户并行提供模型服务
- 评估三值量化模型（BitNet 类）的 CPU 解码速度与精度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: An LLM inference engine for CPUs, written from scratch in C. One binary (`pz`), no GPU, no Python,
> L8: mixture-of-experts models (DeepSeek-V2, Qwen3-MoE) and ordinary GGUF models, and serves them over an
> L105: - The fastest SIMD path picked at startup: AVX-512 VNNI, AVX-512, AVX-VNNI, AVX2, ARM NEON/dotprod

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/project-zero 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-27", "2026-11-29"]
    y-axis "stars" 49 --> 59
    line [53, 52, 53, 54, 50, 55, 56, 57, 58, 58]
```

2026-10-27 53 → 2026-11-29 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `957968301972` · [字段定义](../../DATASET.md)*
