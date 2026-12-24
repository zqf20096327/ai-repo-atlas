# eugene-kamenev/Infernix-dgx-spark-gb10

⭐ 82 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/eugene-kamenev/Infernix-dgx-spark-gb10) · 个人维护

**在 DGX Spark (GB10) 上运行 Qwen 模型的单 GPU 推理引擎**

从零编写的 C++20/CUDA 单 GPU 推理引擎，针对 NVIDIA DGX Spark（GB10，sm_121a，128 GB 统一内存，aarch64 Linux）重调内核；提供 OpenAI/Anthropic 风格 HTTP 服务、视觉多模态、投机解码、LoRA 运行时加载、混合前缀缓存与 7 种 KV 量化格式。面向在 DGX Spark 或 RTX 5090 上本地部署 Qwen 系列模型的用户。需在 Ubuntu 24.04 aarch64 + CUDA 13.0 下从源码编译，仅支持单设备运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic HTTP 服务（chat/completions、responses、messages 端点）带流式与受限解码
- 投机解码：MTP、DFlash2 草稿模型、n-gram 拷贝草稿
- 运行时加载 Hugging Face PEFT LoRA 适配器（--lora/--lora-scale）
- 内容寻址 64-token 前缀缓存 + 7 种 KV cache 格式（bf16/fp8/int8/nvfp4 等）

## 适用场景

- 在 DGX Spark 上本地部署并服务 Qwen3.8/Qwen4 模型
- 通过兼容 OpenAI 的 HTTP API 为应用提供本地推理
- 加载 LoRA 适配器修复多语言输出问题
- 在单张 RTX 5090 上构建运行同一引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch C++20/CUDA single-GPU inference engine retuned for the **NVIDIA DGX Spark** (`NVIDIA GB10`, `sm_121a`
> L8: - **OpenAI & Anthropic HTTP Server**: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, and `/v1/decide` with

## 星数曲线

```mermaid
xychart-beta
    title "eugene-kamenev/Infernix-dgx-spark-gb10 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 88
    line [22, 26, 28, 32, 34, 35, 45, 55, 59, 60, 64, 66, 68, 70, 71, 73, 75, 76, 77, 78, 82, 82]
```

2026-11-28 22 → 2026-12-24 82（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `672a0a0c8bcb` · [字段定义](../../DATASET.md)*
