# enwove/flyx

⭐ 377 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 个人维护 · 中文 README

**零依赖本地 LLM 推理引擎：单二进制运行 GGUF 并提供兼容 API**

FLYX 是一个零依赖的本地 LLM 推理引擎，以约 87 MB 的单个可执行文件发布，无需安装、无需 Python 或 CUDA Toolkit，仅需 NVIDIA 驱动。运行 GGUF 与 .flyx 格式模型，内置推测解码、原生长上下文、按 GPU 的内核调优表，并启动浏览器仪表盘用于模型下载、聊天与监控。通过 OpenAI 与 Anthropic 兼容 API 向浏览器、脚本与编码代理提供服务，支持一键接入 Claude Code / Codex CLI。仅支持 NVIDIA 单 GPU（RTX 30/40/50、L4、L40S、A100、H100）与 Windows/Linux/WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单二进制运行 GGUF 模型，内置推测解码与原生长上下文
- 提供 OpenAI 与 Anthropic 兼容 API，可一键接入 Claude Code / Codex CLI
- 内置 Web 仪表盘：模型管理、聊天、吞吐量与显存监控、7 种语言界面
- 为 16 款 NVIDIA GPU 提供实测内核调优表，自动分配上下文与显存

## 适用场景

- 在消费级 GPU 上本地运行 GGUF 模型并通过 API 供脚本调用
- 为本地编码代理（Claude Code、Codex CLI）提供 OpenAI/Anthropic 兼容端点
- 通过仪表盘监控本地推理的吞吐量与显存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~87 MB Windows `.exe` — fast speculative decod
> L45: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 
> L102: |OpenAI SDKs (Chat Completions, Responses, Completions)|`http://127.0.0.1:8080/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 413
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377]
```

2026-11-25 17 → 2026-12-20 377（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98c8cfd994b0` · [字段定义](../../DATASET.md)*
