# eugene-kamenev/Infernix-dgx-spark-gb10

⭐ 59 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/eugene-kamenev/Infernix-dgx-spark-gb10) · 个人维护

**面向 DGX Spark（GB10）单设备的 Qwen 模型 C++/CUDA 推理引擎**

基于 Infernix 与 NInfer 重写的 C++20/CUDA 单 GPU 推理引擎，针对 NVIDIA DGX Spark（GB10，sm_121a，128 GB 统一内存，aarch64 Linux）重调内核。提供 OpenAI/Anthropic 兼容的 HTTP 服务器（chat completions、responses、messages 等端点），支持流式输出、工具调用恢复与约束解码（JSON Schema/regex/GBNF），内置视觉编码器、多令牌预测与 DFlash2 投机解码、混合前缀缓存与 7 种量化 KV 格式。亦可构建运行于单块 RTX 5090（x86-64）。维护者声明 DGX Spark 相关文档仍在编写中，Dockerfile 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 sm_121a CUDA 内核，统一内存 MoE 驻留与 PLE n-gram 表
- OpenAI 与 Anthropic 兼容 HTTP 服务器，含流式与约束解码
- 支持 MTP/DFlash2/n-gram 投机解码与 7 种 KV cache 量化格式
- 同一源码可在单块 RTX 5090（sm_120a，x86-64）构建运行

## 适用场景

- 在 DGX Spark 上本地运行 Qwen 系列模型并暴露 OpenAI 兼容 API
- 通过投机解码与量化 KV 缓存提升单卡解码吞吐
- 在单块 RTX 5090 上部署 35B 级 Qwen 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch C++20/CUDA single-GPU inference engine retuned for the **NVIDIA DGX Spark** (`NVIDIA GB10`, `sm_121a`
> L8: - **OpenAI & Anthropic HTTP Server**: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, and `/v1/decide` with

## 星数曲线

```mermaid
xychart-beta
    title "eugene-kamenev/Infernix-dgx-spark-gb10 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 19 --> 62
    line [22, 26, 28, 32, 34, 35, 45, 55, 59]
```

2026-11-28 22 → 2026-12-07 59（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5192eea5890c` · [字段定义](../../DATASET.md)*
