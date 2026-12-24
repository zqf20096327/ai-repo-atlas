# dialectmaterial/extensa

⭐ 297 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dialectmaterial/extensa) · 组织维护

**8GB 显存笔记本 GPU 上运行 35B 模型并服务 OpenAI/Anthropic API 的推理引擎**

单个原生 C++20/CUDA 二进制（运行时零 Python），直接读取 Hugging Face safetensors，在 8 GB VRAM 的 NVIDIA GPU 上运行 Qwen4-35B-A3B：三层内存层级将热专家留在 VRAM、全部专家放主机 RAM、embedding 表经 io_uring 从 NVMe 流式读取，配合 DFlash2 无损投机解码与弹性按需分页 KV，上下文可扩展至 1M。本地 serve 同时提供 OpenAI /v1 与 Anthropic Messages API，内置为 Pi/Oh My Pi/Claude Code/Codex CLI/OpenCode 写配置的 setup 命令。预编译二进制仅覆盖部分 GPU 架构，RTX 30 及更早架构须从源码构建；基准数据来自单台笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 GB VRAM GPU 上以 200+ tok/s 运行 35B MoE 模型（官方基准）
- 单一 C++20/CUDA 二进制，运行时零 Python，直接读取 safetensors
- serve 同时提供 OpenAI /v1 与 Anthropic Messages 两个 API
- 内置 setup 命令为 Pi/omp/Claude Code/Codex CLI/OpenCode 写入配置

## 适用场景

- 在显存有限的笔记本 GPU 上本地运行大参数 MoE 模型
- 为本地或云端 coding agent 提供兼容 OpenAI/Anthropic 的 API 端点
- 需要长上下文（最高 1M token）的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** (200+ tok/s single-stream c
> L82: Or connect any OpenAI (`/v1`) or Anthropic Messages client directly (these client env vars satisfy SDK key checks; 

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 325
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297]
```

2026-12-07 16 → 2026-12-24 297（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba8ea558fead` · [字段定义](../../DATASET.md)*
