# eugene-kamenev/Infernix-dgx-spark-gb10

⭐ 83 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/eugene-kamenev/Infernix-dgx-spark-gb10) · 个人维护

**在 DGX Spark（GB10）等单 GPU 上本地运行 Qwen 模型的推理引擎**

基于 C++20/CUDA 从头实现的单 GPU 推理引擎，针对 NVIDIA DGX Spark（GB10，sm_121a，128 GB 统一内存，aarch64 Linux）调优，源码基于 Infernix 与 NInfer。提供 OpenAI/Anthropic 风格 HTTP 服务端点（含流式、工具调用恢复、JSON Schema/GBNF 约束解码）、多模态视觉输入、投机解码（MTP、DFlash2、n-gram）、运行时 Hugging Face PEFT LoRA 加载、混合前缀缓存与多种量化 KV 格式。仅支持单设备运行；模型工件需从 Hugging Face 仓库获取；文档标注仍在编写中。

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

- OpenAI/Anthropic 风格 HTTP 服务：流式、工具调用、JSON Schema/regex/GBNF 约束解码
- 投机解码：MTP、DFlash2 配套草稿模型、n-gram 复制草稿
- 运行时加载 Hugging Face PEFT LoRA（--lora/--lora-scale）
- 提供 Qwen3.8-Flash-Next、Qwen4-35B-A3B、NemoChonk-Nano-95B 等预转换工件与启动预设脚本

## 适用场景

- 在 DGX Spark 上以 OpenAI 兼容 API 本地部署 Qwen 系列模型
- 单 GPU 环境下运行多模态与 MoE 模型并控制 KV 量化格式
- 加载 LoRA 适配器修复多语言生成中的汉字泄漏问题

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch C++20/CUDA single-GPU inference engine retuned for the **NVIDIA DGX Spark** (`NVIDIA GB10`, `sm_121a`
> L8: - **OpenAI & Anthropic HTTP Server**: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, and `/v1/decide` with

## 星数曲线

```mermaid
xychart-beta
    title "eugene-kamenev/Infernix-dgx-spark-gb10 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 89
    line [22, 26, 28, 32, 34, 35, 45, 55, 59, 60, 64, 66, 68, 70, 71, 73, 75, 76, 77, 78, 82, 83, 83]
```

2026-11-28 22 → 2026-12-26 83（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `38aadae5e1f0` · [字段定义](../../DATASET.md)*
