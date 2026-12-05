# RustingStudio/RustingStrata

⭐ 712 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF LLM 推理引擎：超出显存的 MoE 模型可在消费级 GPU 上运行**

纯 Rust 编写的 GGUF 模型推理引擎，面向超出显存容量的 MoE 模型：CUDA 内核用 NVRTC 运行时编译，同一内核也跑在 Vulkan/ROCm 上，不依赖 ggml 或 C++ 构建步骤；装不进显存的专家权重与 GPU 工作并行在 CPU 上执行，专家放置随路由动态调整。提供 serve 命令开放 OpenAI 与 Anthropic 兼容 API、聊天页面、批量并发解码（--parallel）、MTP 投机解码与校准工具。README 自带与 llama.cpp、vLLM 的同机吞吐数据表。Windows/Linux 提供脚本安装与 AUR 包，也可用 cargo 从源码构建。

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

- 纯 Rust + NVRTC 运行时编译 CUDA 内核，同一内核支持 Vulkan 与 HIP/ROCm
- 显存装不下的专家权重自动放到 CPU 并行执行，放置随路由自适应
- serve 提供兼容 OpenAI/Anthropic 的 API、聊天页面与 --parallel 批量并发
- 支持 Qwen3 系列、DeepSeek-V4.1-Flash、GLM-5.3-Flash 等多种 MoE 架构

## 适用场景

- 在 12 GB 消费级显卡上运行超出显存容量的 MoE 大模型
- 给 Open WebUI、Jan、SillyTavern 等兼容 OpenAI 接口的应用提供本地后端
- 多用户并发场景下批量解码提升总吞吐
- 无可用 GPU 的机器上用整数内核 CPU 模式做检查运行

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cfecd1783f44` · [字段定义](../../DATASET.md)*
