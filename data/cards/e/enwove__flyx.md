# enwove/flyx

⭐ 424 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**单文件本地 LLM 推理引擎，为个人与 agent 提供本地推理服务**

以单个 ~77 MB Windows .exe 或 Linux tarball 分发的零依赖本地 LLM 推理引擎：读取 GGUF/.flyx 格式模型，内置投机解码（MTP、DFlash2、DSpark 等）与原生长上下文，按 23 款 NVIDIA GPU 预置调优表并依据显存/内存自动放置。通过 OpenAI 与 Anthropic 兼容 API 向浏览器、脚本与编码 agent 提供服务，内置 Web 仪表盘（模型管理、聊天、吞吐与显存监控、文档输入）。仅要求 NVIDIA 驱动 ≥580，无需 CUDA Toolkit、Python 或 Docker。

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

- 零依赖单文件二进制，CUDA 与 C++ 运行时静态链接，仅需 NVIDIA 驱动 ≥580
- 内置投机解码（MTP/DFlash2/DSpark/EAGLE-4 等）与最高 1M 原生上下文
- 同时提供 OpenAI 与 Anthropic 兼容 API，支持工具调用
- 内置 7 语言 Web 仪表盘：模型下载、聊天、吞吐与显存监控、一键接入编码 agent

## 适用场景

- 在消费级 GPU 本地运行 GGUF 模型并对外提供 OpenAI 兼容接口
- 将 Claude Code / Codex CLI 等编码 agent 接到本地模型
- 在浏览器中下载模型、聊天并监控显存与吞吐
- 离线/内网环境下的长上下文文档问答（含 PDF/Word 等文档输入）

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~77 MB Windows `.exe` — fast speculative decod
> L44: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 
> L157: |GPUs|RTX 30 / 40 / 50 series, L4, L40S, A100, H100 (`sm_80`–`sm_120`; `sm_100` in Linux release)|Single GPU per p

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 453
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392, 403, 414]
```

2026-11-25 17 → 2026-12-24 414（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `17120239c629` · [字段定义](../../DATASET.md)*
