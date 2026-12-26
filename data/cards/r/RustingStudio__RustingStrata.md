# RustingStudio/RustingStrata

⭐ 1,273 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**为本地跑超 VRAM 容量 GGUF MoE 模型的纯 Rust 推理引擎**

纯 Rust 编写的 GGUF 推理引擎，面向放不进显存的 MoE 模型：放不下的专家在 CPU 上与 GPU 计算并行执行。支持 CUDA/Vulkan/HIP 后端，无 C++ 构建步骤、不依赖 ggml。内置聊天页面、OpenAI 兼容服务器与 Anthropic API，支持批量并行解码、MTP draft、LoRA、图像输入、提示缓存与模型校准。提供 Windows/Linux 安装脚本、发布二进制与 AUR 包，模型可从 Hugging Face 下载。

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

- MoE 专家跨 GPU/CPU 分层执行，运行超出 VRAM 的模型
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤、无 ggml
- OpenAI 兼容服务器与内置聊天页面，支持 --parallel 批量解码
- 提供 MTP draft、LoRA、图像输入与 calibrate 校准流程

## 适用场景

- 在 12 GB 显卡上本地运行 25 GB 以上的 Qwen/DeepSeek MoE 模型
- 给 Open WebUI、Jan、SillyTavern 等应用提供本地 OpenAI 兼容接口
- 多人同时使用时批量解码提升总吞吐
- 在 AMD ROCm 或 Intel Arc 显卡上运行 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L125: Any app that takes an OpenAI-compatible address can use `http://127.0.0.1:8080/v1` (Open WebUI, Jan, SillyTavern,

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 418 --> 1350
    line [495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273]
```

2026-11-27 495 → 2026-12-26 1,273（+778）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `12c7b221de85` · [字段定义](../../DATASET.md)*
