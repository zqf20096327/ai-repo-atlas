# enwove/flyx

⭐ 255 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎：单可执行文件跑 GGUF 并提供 OpenAI/Anthropic API**

FLYX 是本地 LLM 推理引擎，打包为约 66 MB 的单文件 Windows 可执行程序或 Linux tarball，无 Python、Docker 等依赖，仅需 NVIDIA 驱动。运行 GGUF 模型，内置投机解码（MTP、DFlash2、DSpark 等多种 drafter）、原生长上下文、按 GPU 型号预置内核调优表，自动按显存/内存分配张量位置。启动后提供 7 语言 Web 仪表盘（模型管理、聊天、吞吐/显存监控）与 OpenAI、Anthropic 兼容 API，支持图像输入与 PDF/Word 等文档读取。提供 CLI 命令 serve/run，也可源码编译或 Docker 运行。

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

- 零依赖单文件运行，仅要求 NVIDIA 驱动 ≥ 580，CUDA 与 C++ 运行时已静态链接
- 内置多种投机解码 drafter（MTP/DFlash2/DSpark/EAGLE-4 等）并自动挂载
- 为 16 款 NVIDIA GPU 预置内核调优表，自动决定上下文长度、K/V 精度与 GPU/RAM 放置
- OpenAI 与 Anthropic 兼容 API，附 Web 仪表盘与一键接入 Claude Code / Codex CLI

## 适用场景

- 在消费级 GPU 本地运行 GGUF 大模型并对外提供 OpenAI 兼容 API
- 为 Claude Code / Codex CLI 等编码代理提供本地模型后端
- 长上下文对话与文档（PDF/Word/Excel）问答
- 监控本地推理的吞吐、显存/内存占用与请求日志

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~66 MB Windows `.exe` — fast speculative decod
> L33: - **No install, no dependencies, ~66 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L35: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 278
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 255]
```

2026-11-25 17 → 2026-12-08 255（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3425776915e3` · [字段定义](../../DATASET.md)*
