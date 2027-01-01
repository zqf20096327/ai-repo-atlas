# turbo-tan/tqllm

⭐ 239 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**在自己的 GPU 上快速运行大型开源模型的 C++ 推理引擎**

用 C++ 编写的 LLM 推理引擎：使用 CUDA、Metal 或 Vulkan 在 NVIDIA、Apple Silicon 和 AMD GPU 上运行大型开放模型，同时小型的密集模型可以在 CPU 上单独运行。提供兼容 OpenAI 的 API 服务、聊天页面和实时监控功能。采用自定义 TurboQuant 权重格式、投机解码和 MoE 专家模型在系统内存中卸载（offloading），使得更大的模型能够适配消费级显卡。通过安装脚本、Homebrew、pip wheel、Docker 镜像或源码构建分发。支持每种模型的硬件矩阵有文档记录；在原生 Windows 上不支持 MoE 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NVIDIA (CUDA)、Apple Silicon (Metal) 和 AMD (Vulkan) 的一套 C++ 程序
- 提供兼容 OpenAI 的 API 服务及内置聊天页面
- TurboQuant 权重、投机解码以及在系统内存中加载 MoE 专家
- 支持从 Docker 和 pip wheel 支持多 GPU 与 CPU-only 服务

## 适用场景

- 在消费级 NVIDIA 显卡上运行超出 VRAM 容量的开源模型
- 在 Apple Silicon Mac 上本地部署 OpenAI 兼容的 LLM API
- 在 RTX 3090 等显卡上以 256K 以上 token 上下文运行模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L43: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L44: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 213 --> 241
    line [215, 217, 219, 220, 224, 225, 226, 227, 229, 233, 236, 239]
```

2026-12-18 215 → 2027-01-01 239（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `75814319d1d2` · [字段定义](../../DATASET.md)*
