# shifulegend/project-zero

⭐ 63 · C · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shifulegend/project-zero) · [官网](https://github.com/shifulegend/project-zero/discussions) · 个人维护

**纯 C 编写的 CPU 端 LLM 推理引擎，单二进制免 GPU**

用 C99 从零实现的 CPU LLM 推理引擎：单二进制 pz，无 Python、无第三方库。支持三元权重模型（BitNet b1.58、Falcon3-1.58bit、Ternary-Bonsai）、MoE 模型（DeepSeek-V2、Qwen3-MoE）与普通 GGUF 模型，提供 OpenAI 兼容 API、内置 Web 聊天、投机解码、LoRA、图像输入、RAG 记忆与工具调用 agent。启动时自动选择 SIMD 路径（AVX-512 VNNI 到 ARM NEON）。GGUF 模型需 x86 AVX2 以上 CPU。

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

- 单二进制、零第三方依赖的 C99 实现，含 OpenAI 兼容 API 与 Web 聊天
- 运行三元模型（BitNet b1.58）、MoE（DeepSeek-V2、Qwen3-MoE）与 GGUF 模型
- 启动时自动选择 SIMD 内核路径：AVX-512 VNNI/AVX2/ARM NEON/标量
- 投机解码、best-of-N、树搜索、LoRA、量化 KV cache 与跨机分层切分

## 适用场景

- 无 GPU 的服务器或个人电脑上运行本地 LLM 并提供 API 服务
- 在低端 CPU（4 vCPU Xeon）上跑 BitNet 类三元模型
- 对推理引擎内核实现与性能调优感兴趣的开发者阅读源码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: An LLM inference engine for CPUs, written from scratch in C. One binary (`pz`), no GPU, no Python,
> L9: mixture-of-experts models (DeepSeek-V2, Qwen3-MoE) and ordinary GGUF models, and serves them over an
> L106: - The fastest SIMD path picked at startup: AVX-512 VNNI, AVX-512, AVX-VNNI, AVX2, ARM NEON/dotprod

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/project-zero 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 56 --> 64
    line [57, 58, 59, 61, 62, 63, 63]
```

2026-11-26 57 → 2026-12-25 63（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8307ec75b3d7` · [字段定义](../../DATASET.md)*
