# eugene-kamenev/Infernix-dgx-spark-gb10

⭐ 71 · C++ · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/eugene-kamenev/Infernix-dgx-spark-gb10) · 个人维护

**面向 DGX Spark (GB10) 单卡运行 Qwen 模型的 CUDA 推理引擎**

从零编写的 C++20/CUDA 单 GPU 推理引擎，针对 NVIDIA DGX Spark（GB10，sm_121a，128 GB 统一内存 LPDDR5X，aarch64 Linux）调优，基于 Infernix 与 NInfer。提供 OpenAI/Anthropic 兼容 HTTP 服务端点、多模态视觉编码、MTP/DFlash2/n-gram 投机解码、运行时 LoRA 加载与混合前缀缓存。仅支持单设备；主要支持 Qwen 系列模型的 .infernix 预转换产物，需在 Ubuntu 24.04 aarch64 + CUDA 13.0 环境下用 CMake/Ninja 源码编译，Dockerfile 标注未测试。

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

- OpenAI/Anthropic 兼容 HTTP 服务端（/v1/chat/completions 等）与流式输出
- 投机解码：MTP、DFlash2 草稿模型、n-gram 复制起草
- 运行时加载 Hugging Face PEFT LoRA 适配器（--lora/--lora-scale）
- 7 种 KV 缓存量化格式（bf16/fp8/int8/nvfp4 等）与跨 GPU/主机/磁盘前缀缓存

## 适用场景

- 在 DGX Spark 上本地部署并服务 Qwen 系列模型
- 为本地推理服务接入 OpenAI/Anthropic 格式 API 客户端
- 加载 LoRA 适配器修复 Qwen4-35B-A3B 多语言汉字泄漏
- 在单张 RTX 5090 上构建运行同一引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch C++20/CUDA single-GPU inference engine retuned for the **NVIDIA DGX Spark** (`NVIDIA GB10`, `sm_121a`
> L8: - **OpenAI & Anthropic HTTP Server**: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, and `/v1/decide` with

## 星数曲线

```mermaid
xychart-beta
    title "eugene-kamenev/Infernix-dgx-spark-gb10 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 18 --> 75
    line [22, 26, 28, 32, 34, 35, 45, 55, 59, 60, 64, 66, 68, 70, 71]
```

2026-11-28 22 → 2026-12-17 71（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `8e8b40226b4e` · [字段定义](../../DATASET.md)*
