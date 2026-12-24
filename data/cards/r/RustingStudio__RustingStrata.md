# RustingStudio/RustingStrata

⭐ 1,213 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**面向 MoE 模型的纯 Rust GGUF 推理引擎与 OpenAI 兼容服务器**

用 Rust 编写的 GGUF 模型推理引擎，面向超出显存容量的 MoE 模型：装不进显存的专家在 CPU 上与 GPU 工作并行执行。提供 CUDA、Vulkan、HIP 三种后端，无 C++ 构建步骤与 ggml 依赖，内置聊天页面、OpenAI 兼容服务器与 `--parallel` 批量并发解码。README 给出与 llama.cpp、vLLM 在 RTX 3060 12 GB 上的吞吐对比数据。Windows/Linux 提供脚本安装与发布二进制，另有 AUR 包；无 GPU 时可用 CPU 参考路径。采用自定义 RustingStrata License 1.0。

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

- 纯 Rust 实现，CUDA/Vulkan/HIP 后端，无 C++ 构建步骤与 ggml 依赖
- MoE 专家超出显存部分在 CPU 与 GPU 并行执行
- OpenAI 兼容服务器与内置聊天页面，支持 Hugging Face 模型下载
- `serve --parallel N` 将多个请求合并为一次批量前向解码（CUDA）

## 适用场景

- 在显存较小的 GPU 上运行装不进显存的 MoE 模型
- 通过 OpenAI 兼容端口接入 Open WebUI、Jan、SillyTavern 等应用
- 在单机上为多个并发用户提供本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 314 --> 1294
    line [395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213]
```

2026-11-25 395 → 2026-12-24 1,213（+818）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `551eb4c18534` · [字段定义](../../DATASET.md)*
