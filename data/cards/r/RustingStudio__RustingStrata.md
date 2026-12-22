# RustingStudio/RustingStrata

⭐ 1,179 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 推理引擎：让超出显存的 MoE 模型本地运行**

面向 MoE 模型的纯 Rust GGUF 推理引擎：装不进 VRAM 的专家在 CPU 上与 GPU 工作并行执行，支持 CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤且不依赖 ggml。提供聊天页面、OpenAI 兼容服务器、批量并发解码（--parallel）与 MTP 草稿。README 给出 RTX 3060 12 GB 上与 llama.cpp 的解码/预填充 tok/s 对比表，并列出 Qwen3/DeepSeek-V4.1-Flash/GLM-5.3-Flash 等支持的模型清单。通过安装脚本或 releases 二进制分发，另有 AUR 包。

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

- 超出 VRAM 的专家在 CPU 上与 GPU 并行运行
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤、不依赖 ggml
- serve --parallel 在单次批处理前向中并发解码多请求
- OpenAI 兼容服务器与内置聊天页面，模型从 Hugging Face 下载

## 适用场景

- 在 12 GB 显卡上运行超出显存容量的 MoE GGUF 模型
- 为 Open WebUI/Jan/SillyTavern 等应用提供本地 OpenAI 兼容端点
- 多客户端并发访问的本地模型托管服务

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
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 279 --> 1260
    line [360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179]
```

2026-11-23 360 → 2026-12-22 1,179（+819）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `84a2d7a8b2e8` · [字段定义](../../DATASET.md)*
