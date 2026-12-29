# dialectmaterial/extensa

⭐ 374 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**在 8 GB 显卡上本地运行 35B 模型并提供 OpenAI/Anthropic API 的推理引擎**

单一 C++20/CUDA 二进制的本地推理服务器，直接读取 Hugging Face safetensors，无需 Python 运行时。通过三级内存层次（VRAM/主机内存/NVMe 流式读取）、DFlash2 投机解码与按需分页 KV 缓存，将 MoE 模型部署在 8 GB 级 GPU 上。同时提供 OpenAI /v1 与 Anthropic Messages 两种 API，并内置为 Pi、Oh My Pi、Claude Code、Codex CLI、OpenCode 写入配置的 setup 助手。限制：v1.0.0 一次只处理一个推理请求；GPU 数据来自单台笔记本测试机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一原生 C++20/CUDA 二进制，运行时零 Python 依赖
- 同时提供 OpenAI /v1 与 Anthropic Messages 两种 API
- 内置为 Pi/Oh My Pi/Claude Code/Codex CLI/OpenCode 写配置的 setup 助手
- 三级内存层次：VRAM 内存 NVMe 经 io_uring 流式加载

## 适用场景

- 在 8 GB 显存的笔记本 GPU 上本地运行 35B MoE 模型
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容的本地推理端点
- 长上下文（最高 1M）文档问答与检索任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** (200+ tok/s single-stream c
> L88: Or connect any OpenAI (`/v1`) or Anthropic Messages client directly (these client env vars satisfy SDK key checks; 

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 21 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 409
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297, 344, 354, 362, 374, 374]
```

2026-12-07 16 → 2026-12-29 374（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7bd03c70f2b5` · [字段定义](../../DATASET.md)*
