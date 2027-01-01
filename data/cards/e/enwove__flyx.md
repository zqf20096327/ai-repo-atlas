# enwove/flyx

⭐ 484 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎：单文件跑 GGUF 模型并提供 OpenAI/Anthropic API**

FLYX 是一个零依赖的本地 LLM 推理引擎，随附 CPU 渲染的桌面控制台 flyx-ui。读取 GGUF 模型，内置投机解码（MTP、DFlash2、DSpark、prompt lookup）与原生长上下文，内置 23 款 NVIDIA GPU 的实测调优表并按显存自动分配上下文与 K/V 精度。通过 OpenAI 与 Anthropic 兼容 API 向脚本和编码 agent 提供服务。以单文件 Windows .exe、ZIP 或 Linux tarball 分发，仅需 NVIDIA 驱动（≥580），也可源码编译或 Docker 部署。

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

- 零依赖单文件分发，CUDA 与 C++ 运行时静态链接，仅需 NVIDIA 驱动（≥580）
- 内置投机解码（MTP/DFlash2/DSpark/prompt lookup）与逐 GPU 实测调优表
- 提供 OpenAI 与 Anthropic 兼容 API，可一键启动 Claude Code / Codex CLI
- 原生桌面控制台 flyx-ui：模型管理、聊天、吞吐与显存监控

## 适用场景

- 在没有 Python 和 Docker 环境的 Windows/Linux 机器上本地运行 GGUF 模型
- 给 Claude Code、Codex CLI 等编码 agent 提供本地推理后端
- 在消费级 GPU 上跑长上下文会话（README 称 16 GB 显存可跑 1M 上下文）
- 用 Docker 按卡部署带 API key 的推理容器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine paired with a native CPU-rendered desktop console (`flyx-ui`, 0 MiB 
> L40: - **No install, no dependencies** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is required
> L42: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 203 --> 509
    line [228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392, 403, 414, 424, 435, 443, 453, 466, 476, 484]
```

2026-12-03 228 → 2027-01-01 484（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4b5cb02fc260` · [字段定义](../../DATASET.md)*
