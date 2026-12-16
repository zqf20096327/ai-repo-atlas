# enwove/flyx

⭐ 339 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎，单文件运行并兼容 OpenAI/Anthropic API**

FLYX 是一个零依赖的本地 LLM 推理引擎，Windows 以约 66 MB 单文件 .exe 分发，Linux 提供 tarball，CUDA 与 C++ 运行时静态链接，仅需 NVIDIA 驱动。运行 GGUF/.flyx 格式模型，内置推测解码（MTP、DFlash2、DSpark、EAGLE-4 等）、原生长上下文与按 GPU 预调的内核表，自动根据显存/内存分配上下文长度与 K/V 精度。附带浏览器仪表盘（模型管理、聊天、吞吐与显存监控），并通过 OpenAI 与 Anthropic 兼容 API 服务给脚本和编码 agent。限制：面向 NVIDIA GPU（sm_80–sm_120），单进程单卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置推测解码（MTP/DFlash2/DSpark/EAGLE-4/prompt lookup），部分自动挂载 drafter
- 原生长上下文：16 GB 显存 + 32 GB 内存可运行 1M 上下文模型
- 内置 Web 仪表盘：模型下载、聊天、吞吐/显存/请求监控
- OpenAI 与 Anthropic 兼容 API，一键接入 Claude Code / Codex CLI

## 适用场景

- 在没有 Python/Docker 环境的 Windows 或 Linux 机器上本地运行 GGUF 模型
- 给本地编码 agent 提供 OpenAI/Anthropic 兼容的推理端点
- 在消费级 GPU 上跑长上下文会话与图像/PDF 文档问答
- 用仪表盘监控模型吞吐、显存与 agent 请求日志

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~66 MB Windows `.exe` — fast speculative decod
> L47: - **No install, no dependencies, ~66 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L49: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 360
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329]
```

2026-11-25 17 → 2026-12-16 329（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b22e81f9016f` · [字段定义](../../DATASET.md)*
