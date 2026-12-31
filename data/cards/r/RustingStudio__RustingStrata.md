# RustingStudio/RustingStrata

⭐ 1,361 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 本地推理引擎：显存放不下的 MoE 模型可跑**

用 Rust 编写的 GGUF 推理引擎，面向装不进 VRAM 的 MoE 模型：放不下的专家在 CPU 上与 GPU 工作同时执行。支持 CUDA/Vulkan/HIP 后端，无 C++ 构建步骤、不依赖 ggml；提供聊天页面与 OpenAI 兼容服务器（兼容 Anthropic API），支持批量并行解码、可选 RAM watchdog、KV cache 分页、图像输入与 LoRA。通过安装脚本/releases 二进制/AUR 包分发，基准与 llama.cpp、vLLM 对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家超出 VRAM 部分在 CPU 上与 GPU 并行运行
- OpenAI 兼容服务器与内置聊天页面，支持批量并行解码
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤且不依赖 ggml
- 可选 RAM watchdog 防止脏页溢出写穿 SSD

## 适用场景

- 在 12 GB 显卡上运行 27 GB 级别的 MoE 模型
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地推理后端
- 单机多用户并发对话服务（HOSTING 场景）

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 506 --> 1438
    line [583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273, 1292, 1306, 1345, 1361]
```

2026-12-02 583 → 2026-12-31 1,361（+778）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `01427e69a8e2` · [字段定义](../../DATASET.md)*
