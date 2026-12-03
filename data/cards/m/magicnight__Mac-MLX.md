# magicnight/Mac-MLX

⭐ 90 · Swift · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/magicnight/Mac-MLX) · [官网](https://macmlx.app/) · 个人维护

**Apple Silicon 原生 macOS 本地 LLM 推理应用与 CLI**

基于 Apple MLX 的本地 LLM 推理应用，提供 SwiftUI 桌面端、CLI/TUI 与常驻的 OpenAI 兼容 API 服务器。引擎为 Swift 进程内实现，支持文本与 15 种 VLM 架构（模型至约 70B）、连续批处理、分层 KV 缓存、投机解码、LoRA 适配器与 MCP server。附带 MLX 语音转写/合成、结构化输出、rerank/embeddings 端点及硬件活动面板。要求 macOS 14+ 与 Apple Silicon，DMG 安装，无 Python 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Swift 进程内 MLX 引擎，支持文本与 15 种 VLM 架构（至约 70B）
- 常驻 OpenAI 兼容 API，另提供 Responses API、Ollama NDJSON 与 Anthropic Messages 兼容层
- 连续批处理、分层 KV 缓存（RAM+SSD）与投机解码
- MLX 语音转写/合成（/v1/audio 端点）与 MLX OCR 识别

## 适用场景

- 在 Apple Silicon Mac 上本地运行和对话大模型
- 给 Cursor、Codex、Claude Code 等客户端接入本地 API 端点
- 用 CLI 下载模型、跑单条提示并启动本地推理服务
- 本地进行语音转写与 embeddings/rerank 任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: macMLX runs local LLMs on Apple Silicon with a first-class native macOS
> L9: newcomers, a proper CLI for developers, and an always-on OpenAI-compatible
> L59: - **Engine & models** — in-process MLX Swift engine (text + 15 VLM architectures with dedicated OCR-model recogniti

## 星数曲线

```mermaid
xychart-beta
    title "magicnight/Mac-MLX 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 79 --> 91
    line [80, 83, 80, 84, 85, 86, 87, 88, 89, 90, 90]
```

2026-10-31 80 → 2026-12-03 90（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a7664550f727` · [字段定义](../../DATASET.md)*
