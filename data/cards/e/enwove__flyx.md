# enwove/flyx

⭐ 466 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖本地 LLM 推理引擎，为个人与开发者本地运行 GGUF 模型**

FLYX 是一个零依赖的本地 LLM 推理引擎，以约 80 MB 的单文件发布，内置推测解码（MTP、DFlash2、DSpark、prompt lookup）与原生长上下文，自带 CPU 渲染的桌面控制台 flyx-ui 用于模型下载、对话与吞吐/显存监控。面向想在自己 GPU 上跑模型并向脚本与编码 agent 提供 API 的用户，通过 OpenAI 与 Anthropic 兼容端点对外服务。限制：仅支持列出的特定 GGUF 架构，要求 NVIDIA 驱动 ≥580，提供 23 种 NVIDIA GPU 的实测调优表。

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

- 单文件便携发布，CUDA 与 C++ 运行时静态链接，无需 CUDA Toolkit、Python 或 Docker
- 内置推测解码（MTP、DFlash2、DSpark、prompt lookup）与自动 K/V 精度、上下文、显存放置规划
- 通过 OpenAI 与 Anthropic 兼容 API 提供服务，可从控制台一键启动 Claude Code / Codex CLI
- 提供实测的 23 种 NVIDIA GPU 内核调优表并自动配置，无手动参数

## 适用场景

- 在自己显卡上本地运行 GGUF 模型并监控显存与吞吐
- 给本地脚本和编码 agent 提供 OpenAI/Anthropic 兼容 API
- 消费级显卡上跑长上下文会话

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 131 --> 496
    line [161, 204, 228, 235, 240, 250, 255, 260, 278, 285, 293, 308, 320, 329, 339, 359, 367, 377, 384, 392, 403, 414, 424, 435, 443, 453, 466]
```

2026-12-01 161 → 2026-12-30 466（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b076adcb73fc` · [字段定义](../../DATASET.md)*
