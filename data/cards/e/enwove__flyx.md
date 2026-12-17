# enwove/flyx

⭐ 339 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**本地 LLM 推理引擎：免依赖运行 GGUF 模型并提供兼容 API**

FLYX 是零依赖的本地 LLM 推理引擎，以约 87 MB 的 Windows 可执行文件或 Linux tarball 分发，运行 GGUF 与 .flyx 格式模型，通过 OpenAI 和 Anthropic 兼容 API 提供服务。内置投机解码（MTP、DFlash2、DSpark 等）、原生长上下文、按 GPU 预调优的内核表与网页仪表盘（模型管理、聊天、吞吐监控）。仅要求 NVIDIA 驱动 ≥ 580，无需 CUDA Toolkit、Python 或 Docker；支持从源码构建（CUDA 13、CMake）。支持 Qwen、Gemma、gpt-oss 等架构及图像、文档输入。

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

- 单文件免安装分发，CUDA 与 C++ 运行时已链接，仅依赖 NVIDIA 驱动（≥ 580）
- 内置多种投机解码（MTP/DFlash2/DSpark/EAGLE-4 等），可自动挂载 drafter
- 提供 OpenAI 与 Anthropic 兼容 API 及网页仪表盘（聊天、遥测、模型管理）
- 支持 GGUF 与 .flyx 格式、图像与文档输入、LoRA 适配器

## 适用场景

- 在消费级 GPU 本地运行 GGUF 模型给脚本和浏览器使用
- 为本地编码 Agent（如 Claude Code）提供兼容 API 端点
- 通过仪表盘监控模型吞吐与显存/内存占用
- 在无 Python、无 Docker 环境中部署推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~87 MB Windows `.exe` — fast speculative decod
> L43: - **No install, no dependencies, ~87 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L45: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 371
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339]
```

2026-11-25 17 → 2026-12-17 339（+322）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f287289da4e3` · [字段定义](../../DATASET.md)*
