# enwove/flyx

⭐ 392 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎：单二进制运行 GGUF 并提供兼容 API**

FLYX 是一个零依赖的本地 LLM 推理引擎，打包为约 77 MB 的 Windows .exe 或 Linux tarball，无需 CUDA Toolkit、Python 或 Docker，仅需 NVIDIA 驱动（≥580）。运行 GGUF 模型，内置投机解码（MTP、DFlash2、DSpark 等）、原生长上下文、按 GPU 的内核调优表，并提供 Web 仪表盘管理模型、聊天与监控吞吐/显存。通过 OpenAI 与 Anthropic 兼容 API 向浏览器、脚本和编码 agent 提供服务。支持 Windows、Linux 与 WSL2，单 GPU 每进程。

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

- 内置投机解码（MTP/DFlash2/DSpark 等），README 称最高 6× 加速
- 零依赖单二进制，CUDA 与 C++ 运行时已链接，仅需 NVIDIA 驱动 ≥580
- 内置 Web 仪表盘（7 语言）：模型管理、聊天、吞吐与显存监控
- OpenAI 与 Anthropic 兼容 API，一键接入 Claude Code / Codex CLI

## 适用场景

- 在消费级 GPU 上本地运行 GGUF 模型并服务 OpenAI/Anthropic 兼容 API
- 为编码 agent（Claude Code、Codex CLI 等）提供本地推理后端
- 通过 Web 仪表盘下载模型、对话并监控显存与吞吐
- 消费级显存（16 GB VRAM + 32 GB RAM）运行百万级原生上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~77 MB Windows `.exe` — fast speculative decod
> L41: - **No install, no dependencies, ~77 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L43: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 429
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392]
```

2026-11-25 17 → 2026-12-22 392（+375）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8644d62f69af` · [字段定义](../../DATASET.md)*
