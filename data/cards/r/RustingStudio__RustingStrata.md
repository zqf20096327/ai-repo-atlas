# RustingStudio/RustingStrata

⭐ 712 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF LLM 推理引擎：让超显存 MoE 模型在消费级 GPU 上运行**

纯 Rust 编写的 GGUF 模型推理引擎，面向超出 VRAM 容量的 MoE 模型：CUDA 内核经 NVRTC 运行时编译，同一内核可在 Vulkan 上运行，装不进显存的专家在 CPU 上与 GPU 并行执行且放置随路由自适应。提供 OpenAI/Anthropic 兼容 API 服务器、聊天页面与 CLI 交互界面，支持从 Hugging Face 下载模型，支持批量并行解码、MTP 草稿、视觉输入与 LoRA。支持 Qwen3、DeepSeek-V4.1、GLM-5.3 等多种架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，CUDA 内核运行时编译（NVRTC），无 C++ 构建步骤
- 专家超出显存时在 CPU 上与 GPU 并行运行，放置随路由自适应
- serve --parallel N 将多请求合入一次批量前向解码
- 提供 OpenAI/Anthropic 兼容服务器、聊天页面与终端交互界面

## 适用场景

- 在 12 GB 显卡上运行超出显存容量的 MoE 模型
- 本地起一个 OpenAI 兼容 API 供 Open WebUI/SillyTavern 等应用接入
- 为多人同时使用搭建本地推理服务并做负载测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. The CUDA kernels are
> L70: Then `rustingstrata serve --gpu --open` opens the chat page, which downloads models, and `rustingstrata interface`
> L113: your models folder. Any app that takes an OpenAI-compatible address (Open WebUI, Jan, SillyTavern, code editors) c

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 782
    line [3, 10, 145, 195, 214, 226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712]
```

2026-11-01 3 → 2026-12-05 712（+709）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c61fa7cfabdc` · [字段定义](../../DATASET.md)*
