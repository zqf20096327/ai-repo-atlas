# enwove/flyx

⭐ 367 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖单文件本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

FLYX 是本地 LLM 推理引擎，以约 87 MB 单文件可执行程序分发，运行 GGUF 与 .flyx 格式模型，并通过 OpenAI 与 Anthropic 兼容 API 供浏览器、脚本和编码 agent 调用。内置投机解码（MTP、DFlash2、DSpark 等）、原生长上下文（宣称最高 1M）、按 GPU 预调优的内核表与自动显存/内存分配；内置 Web 面板管理模型、聊天、查看吞吐与显存占用，支持从面板直接启动 Claude Code / Codex CLI。要求 NVIDIA 驱动 ≥ 580，支持 Windows/Linux/WSL2，支持 Docker 可选部署。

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

- 零依赖单文件分发，CUDA 与 C++ 运行时静态链接，仅需 NVIDIA 驱动 ≥ 580
- 内置投机解码（MTP、DFlash2、DSpark、EAGLE-4 等）与按 GPU 的内核调优表
- 通过 OpenAI 与 Anthropic 兼容 API 服务本地模型，含工具调用与文档/图像输入
- 内置 Web 面板：模型搜索下载、聊天、吞吐/显存监控与 agent 一键集成

## 适用场景

- 在没有 Python/Docker 环境的消费级 GPU 电脑上运行 GGUF 模型
- 为本地编码 agent（Claude Code、Codex CLI 等）提供 OpenAI/Anthropic 兼容接口
- 在长上下文场景下处理超长文档与 PDF/Office 文件输入

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~87 MB Windows `.exe` — fast speculative decod
> L45: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 
> L154: |GPUs|RTX 30 / 40 / 50 series, L4, L40S, A100, H100 (`sm_80`–`sm_120`; `sm_100` in Linux release)|Single GPU per p

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 402
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367]
```

2026-11-25 17 → 2026-12-19 367（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c48498990533` · [字段定义](../../DATASET.md)*
