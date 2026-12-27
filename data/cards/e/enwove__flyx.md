# enwove/flyx

⭐ 443 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**单文件本地 LLM 推理引擎：零依赖运行 GGUF 模型并供 API**

FLYX 是一个零依赖的本地 LLM 推理引擎，以单个约 77 MB 的 Windows exe 或 Linux tarball 分发，CUDA 与 C++ 运行时已链接在内，仅需 NVIDIA 驱动（≥ 580），不需要 CUDA Toolkit、Python 或 Docker。它读取 GGUF 模型文件，内置投机解码（MTP、DFlash2、DSpark、prompt lookup）与原生长上下文，附带 23 种 NVIDIA GPU 的实测调优表并按可用显存/内存自动分配上下文长度、K/V 精度与放置位置。启动后进入网页仪表盘（7 种语言），支持模型搜索下载、图文聊天、实时吞吐与显存监控，并通过 OpenAI 与 Anthropic 兼容 API 向脚本和编码 agent 提供服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单文件（~77 MB），仅要求 NVIDIA 驱动 ≥ 580，无需 CUDA Toolkit/Python
- 内置投机解码（MTP、DFlash2、DSpark、prompt lookup）并自动挂载 drafter
- 面向 23 种 NVIDIA GPU 的实测调优表，自动决定上下文长度、K/V 精度与显存/内存放置
- 提供 OpenAI 与 Anthropic 兼容 API、7 语言网页仪表盘与遥测端点

## 适用场景

- 在消费级 GPU 上本地运行 GGUF 模型并通过 API 提供服务
- 为 Claude Code、Codex CLI 等编码 agent 提供本地模型后端
- 通过仪表盘监控吞吐、显存/内存占用与会话日志
- 在 16 GB 显存机器上运行长上下文或超大模型（主机内存卸载）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~77 MB Windows `.exe` — fast speculative decod
> L41: - **Tuned per GPU, zero manual flags** — Ships measured kernel tuning tables for 23 NVIDIA GPUs and automatically s
> L44: - **One-click coding agent integration** — Speaks OpenAI (Chat Completions, Responses) and Anthropic Messages with 

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 78 --> 476
    line [111, 131, 161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392, 403, 414, 424, 435, 443]
```

2026-11-28 111 → 2026-12-27 443（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5863e81de710` · [字段定义](../../DATASET.md)*
