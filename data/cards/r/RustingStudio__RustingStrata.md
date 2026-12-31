# RustingStudio/RustingStrata

⭐ 1,361 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 个人维护

**纯 Rust 的 GGUF 本地推理引擎，MoE 模型超显存也能跑**

面向放不进显存的 MoE GGUF 模型的本地推理引擎：装不下的专家在 CPU 上与 GPU 工作并行执行，支持 CUDA/Vulkan/HIP 后端，无 C++ 构建步骤、不依赖 ggml。提供聊天页面与 OpenAI 兼容服务器（/v1 端点），支持并行批量解码、MTP 草稿、LoRA、图像输入、RPC 跨机分层与可选的 RAM 看门狗。提供 Windows/Linux 安装脚本与预编译二进制，另有 AUR 包与 cargo 构建方式。README 以与 llama.cpp 的对比表格呈现性能数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 模型超出 VRAM 的专家在 CPU 上与 GPU 并行运行
- OpenAI 兼容服务器与聊天页面，可接 Open WebUI/Jan/SillyTavern
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤
- --parallel N 批量并行解码与可选 RAM 看门狗

## 适用场景

- 在 12 GB 显卡上运行 25 GB 以上的 MoE GGUF 模型
- 为本地 OpenAI 兼容客户端提供推理后端
- 多客户端并发访问同一本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L121: Run `rustingstrata` with no arguments, or double-click `rustingstrata.exe` on Windows. It starts a server on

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4e6bb4e55ca` · [字段定义](../../DATASET.md)*
