# RustingStudio/RustingStrata

⭐ 665 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 个人维护

**为 MoE GGUF 模型提供纯 Rust 推理引擎，支持超出显存的模型运行**

纯 Rust 编写的 GGUF 推理引擎，面向放不进显存的 MoE 模型：CUDA 核由 NVRTC 运行时编译并可在 Vulkan 上复用，无 C++ 构建步骤与 ggml；放不进显存的专家在 CPU 上与 GPU 工作并行执行，专家放置随路由自适应。内置 OpenAI/Anthropic 兼容 API 服务器与聊天页面，支持批量并发解码、MTP 草稿、LoRA 适配器与图像输入。提供 Windows/Linux 安装脚本、AUR 包与 cargo 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家超出显存时在 CPU 与 GPU 并行运行，放置随路由自适应
- CUDA 核运行时编译（NVRTC），同一套核可跑 Vulkan，无 C++ 构建步骤
- serve --parallel 将多请求合并为一次批量前向解码
- 提供 OpenAI 兼容 /v1 地址与 Anthropic API、MCP 工具

## 适用场景

- 在 12 GB 显卡上本地运行 27 GB 级 MoE GGUF 模型
- 给 Open WebUI/SillyTavern/代码编辑器提供本地 OpenAI 兼容接口
- 多人共用一台机器同时聊天（批量并发推理）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. The CUDA kernels are
> L70: Then `rustingstrata serve --gpu --open` opens the chat page, which downloads models, and `rustingstrata interface`
> L113: your models folder. Any app that takes an OpenAI-compatible address (Open WebUI, Jan, SillyTavern, code editors) c

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 731
    line [3, 10, 145, 195, 214, 226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665]
```

2026-11-01 3 → 2026-12-04 665（+662）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `10442e315196` · [字段定义](../../DATASET.md)*
