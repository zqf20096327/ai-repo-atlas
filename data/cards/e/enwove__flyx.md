# enwove/flyx

⭐ 161 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**单文件零依赖的本地 LLM 推理引擎，带网页仪表盘**

FLYX 是零依赖的本地 LLM 推理引擎，Windows 为单个约 58 MB 的 .exe（CUDA 与 C++ 运行时已链接），Linux 提供 tarball，仅需 NVIDIA 驱动（≥580）即可运行。读取 GGUF/NVFP4 与 .flyx 格式模型，内置投机解码（MTP/DFlash2/DSpark/prompt lookup），按 GPU 预置内核调优表并依据可用显存/内存自动分配上下文与 K/V 精度。通过浏览器仪表盘（7 种语言）管理模型、聊天与监控吞吐/显存，并以 OpenAI 与 Anthropic 兼容 API 对外提供服务，可从界面一键启动 Claude Code / Codex CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置投机解码（MTP、DFlash2、DSpark、prompt lookup），README 附四块 NVIDIA GPU 的逐 token 验证数据
- 单文件零依赖分发：CUDA/C++ 运行时已链接，仅需 NVIDIA 驱动 ≥580，无需 Python 或 Docker
- 内置 7 语言网页仪表盘：模型搜索/下载、图文聊天、吞吐与显存/内存监控、Agent 集成入口
- 同时提供 OpenAI（Chat Completions/Responses）与 Anthropic Messages 兼容端点，支持图像输入与工具调用

## 适用场景

- 在没有安装 Python/CUDA Toolkit 的 Windows 电脑上直接运行 GGUF 模型
- 给本地编码 Agent（Claude Code、Codex CLI 等）提供 OpenAI/Anthropic 兼容的本地 API 端点
- 在消费级显卡上运行长上下文会话并实时监控显存与吞吐
- 通过 Docker 以固定密钥方式部署单卡推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~58 MB Windows `.exe` — fast speculative decod
> L32: - **No install, no dependencies, ~58 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L34: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3 --> 175
    line [17, 37, 56, 111, 131, 161]
```

2026-11-25 17 → 2026-11-30 161（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `13f3a75f290f` · [字段定义](../../DATASET.md)*
