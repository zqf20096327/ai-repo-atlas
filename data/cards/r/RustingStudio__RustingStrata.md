# RustingStudio/RustingStrata

⭐ 1,292 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**面向本地用户的纯 Rust GGUF 推理引擎，MoE 超显存也可跑**

纯 Rust 编写的 GGUF 推理引擎，针对放不进显存的 MoE 模型：装不下的专家在 CPU 上与 GPU 计算并行执行。支持 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 构建步骤、不依赖 ggml；内置聊天页面、OpenAI 兼容服务器与多请求批量解码（serve --parallel）。Windows/Linux 提供一键安装脚本与发布版二进制，另有 AUR 包与 rustingstrata update 自更新机制。BENCHMARKS 文档给出与 llama.cpp 的对比数据。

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

- MoE 专家超显存部分在 CPU 与 GPU 并行执行
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤、无 ggml
- OpenAI 兼容服务器与内置聊天页面，可从 Hugging Face 下载模型
- serve --parallel 单批合并多请求解码

## 适用场景

- 在 12 GB 显卡上运行超出显存容量的 MoE 模型
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地推理端点
- 单人开发机上同时服务多路流式聊天请求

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 449 --> 1368
    line [525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273, 1292]
```

2026-11-28 525 → 2026-12-27 1,292（+767）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8a2d073463ed` · [字段定义](../../DATASET.md)*
