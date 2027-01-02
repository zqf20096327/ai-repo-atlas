# RustingStudio/RustingStrata

⭐ 1,368 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 编写的 GGUF 本地推理引擎，支持超出显存的 MoE 模型**

RustingStrata 是面向 GGUF 模型的纯 Rust 推理引擎，针对放不进显存的 MoE 模型：放不下的专家在 CPU 上与 GPU 计算并行执行。支持 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 编译步骤、语言推理不依赖 ggml。提供聊天页面和 OpenAI 兼容服务器，任何接受 OpenAI 地址的应用均可接入。README 给出与 llama.cpp 在 RTX 3060 12 GB 上的对比数据，附 RAM watchdog、KV cache 分页、视觉输入与 LoRA 等机制说明。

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

- MoE 专家超出 VRAM 部分在 CPU 与 GPU 并行执行
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤
- OpenAI 兼容服务器与内置聊天页面，支持 --parallel 批量并发解码
- 可选 RAM watchdog 防止脏页溢出到页面文件

## 适用场景

- 在 12 GB 显卡上本地运行 27 GB 级 MoE 模型文件
- 给 Open WebUI/Jan/SillyTavern 等应用提供本地 OpenAI 兼容接口
- 多用户并发场景下的本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml for language inference. It has a chat page and an OpenAI-compatible server.
> L87: `--gpu` picks CUDA when it loads, else Vulkan. `--backend cuda`, `--backend vulkan` or `--backend hip` chooses one.

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 595 --> 1438
    line [665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273, 1292, 1306, 1345, 1361, 1368, 1368]
```

2026-12-04 665 → 2027-01-02 1,368（+703）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `deac4507a196` · [字段定义](../../DATASET.md)*
