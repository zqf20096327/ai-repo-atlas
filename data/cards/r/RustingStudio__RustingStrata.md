# RustingStudio/RustingStrata

⭐ 1,086 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 个人维护

**本地推理引擎：让超出显存的 GGUF MoE 模型在 CPU+GPU 上运行**

纯 Rust 编写的 GGUF 模型推理引擎，面向装不进 VRAM 的 MoE 模型：放不进显存的专家在 CPU 上与 GPU 计算同时执行。支持 CUDA、Vulkan 与实验性 HIP 后端，无需 C++ 构建步骤、不依赖 ggml。内置聊天页面与 OpenAI 兼容服务器（描述中提及 Anthropic 兼容接口），支持多请求合并批处理解码、MTP draft、LoRA 与图像输入。通过脚本安装二进制或 releases 页获取，模型从 Hugging Face 下载。README 提供 RTX 3060 12 GB 上与 llama.cpp 的对比数据。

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

- 纯 Rust 实现，无 C++ 构建步骤、不依赖 ggml
- MoE 专家溢出部分在 CPU 与 GPU 并行执行
- 支持 CUDA/Vulkan/HIP 三种 GPU 后端
- OpenAI 兼容服务器与聊天页面，支持并行批处理解码

## 适用场景

- 在 12 GB 显存显卡上运行 27 GB 级别的 MoE 模型文件
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地推理端点
- 为多人同时使用提供本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L113: Any app that takes an OpenAI-compatible address can use `http://127.0.0.1:8080/v1` (Open WebUI, Jan, SillyTavern,

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 205 --> 1166
    line [285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086]
```

2026-11-19 285 → 2026-12-18 1,086（+801）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `372071d1b0ce` · [字段定义](../../DATASET.md)*
