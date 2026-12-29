# seanyourhighness/L0xRE-Runtime

⭐ 73 · Cuda · 推送 2026-12-25 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX 30/40/50 GPU 上本地运行 Qwen 等模型的运行时**

基于 llama.cpp 的本地推理运行时，提供 Windows/Linux 引导安装器，打包 CUDA 13.3 与编译器运行库，无需单独安装 CUDA Toolkit。通过 profile 选择模型与量化档位（512K/1M 上下文），内置 OpenAI 兼容服务器与 WebUI，支持 DFlash2 投机解码与按需视觉。对上游 llama.cpp main 采用带标记的薄钩子架构并例行 rebase。要求 RTX 30/40/50 系列 GPU（12 GB VRAM，或 8 GB 用 qwen4-8gb）及兼容驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地服务器与内置 WebUI（127.0.0.1:8080）
- 512K/1M 上下文 profile 与按需视觉
- DFlash2 投机解码与 --low-vram 显存控制
- 基于上游 llama.cpp main 的薄钩子架构（每周 rebase）

## 适用场景

- 在没有云服务的本地 GPU 上运行 Qwen/Inkling 模型
- 为桌面客户端提供 OpenAI 兼容的本地 API 端点
- 在 12 GB 显存显卡上以低显存 profile 运行长上下文对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **Inkling**, **Qwen4**, **Muse Glimmer 1.5**, and **Qwen3.8 27B** on your own NVIDIA RTX GPU. The guided install
> L26: Starting in `v0.2.0`, L0xRE ships from the cleaned-up `l0xre-next` architecture built directly on upstream `llama.c
> L54: Use an **RTX 30, 40 or 50 series GPU with at least 12 GB VRAM** (or 8 GB with `qwen4-8gb`) and a CUDA 13.3-compatib

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 46 --> 75
    line [48, 51, 52, 53, 54, 64, 70, 73, 73]
```

2026-12-14 48 → 2026-12-29 73（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `05b5cac6eef6` · [字段定义](../../DATASET.md)*
