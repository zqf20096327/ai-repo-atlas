# enwove/flyx

⭐ 453 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**面向本地用户的零依赖 LLM 推理引擎，运行 GGUF 并提供 OpenAI/Anthropic 兼容 API**

FLYX 是零依赖的本地 LLM 推理引擎，以约 82 MB 单文件 Windows .exe 或 Linux tarball 分发，运行支持的 GGUF 模型并通过 OpenAI/Anthropic 兼容 API 提供服务。内置推测解码（MTP、DFlash2、DSpark、prompt lookup），为 23 款 NVIDIA GPU 内置调优表，支持最长 1M 原生上下文与 CPU/host offload。附带 CPU 渲染的桌面控制台 flyx-ui，提供模型管理、聊天、吞吐与显存监控；另提供 C/Python SDK、Docker 镜像与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单文件分发，仅需 NVIDIA 驱动（≥580），无需 CUDA Toolkit/Python/Docker
- 内置推测解码（MTP、DFlash2、DSpark、prompt lookup）
- 23 款 NVIDIA GPU 的实测调优表，自动分配上下文长度、K/V 精度与 GPU/RAM 放置
- 原生桌面控制台 flyx-ui：模型管理、文本与图像聊天、吞吐与内存监控

## 适用场景

- 在没有安装环境的本地 PC 上直接运行 GGUF 模型
- 为 Claude Code、Codex CLI 等编码代理提供本地推理后端
- 在消费级显卡上运行长上下文会话（16 GB VRAM + 32 GB 内存可跑 1M 上下文）
- 用 Docker 容器做固定配置的单卡部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine paired with a native CPU-rendered desktop console (`flyx-ui`, 0 MiB 
> L43: - **No install, no dependencies** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is required
> L45: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 132 --> 482
    line [161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392, 403, 414, 424, 435, 443, 453, 453]
```

2026-11-30 161 → 2026-12-29 453（+292）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `83880be19569` · [字段定义](../../DATASET.md)*
