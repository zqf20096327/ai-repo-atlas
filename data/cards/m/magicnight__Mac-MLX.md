# magicnight/Mac-MLX

⭐ 93 · Swift · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/magicnight/Mac-MLX) · [官网](https://macmlx.app/) · 个人维护

**Apple Silicon 上的原生 macOS 本地 LLM 推理应用与 CLI**

基于 Apple MLX 的原生 macOS 应用，提供 SwiftUI GUI、CLI（macmlx pull/run/serve）与常驻的 OpenAI 兼容 API 服务器，在 Apple Silicon 上本地运行 LLM，无需 Python。支持文本与多种 VLM 架构、连续批处理、KV 缓存、投机解码、LoRA、语音转写/合成、结构化输出与工具调用，兼容 Anthropic Messages 与 Ollama NDJSON 等接口，可对接 Codex、Claude Code 等外部工具。要求 macOS 14.0+ 与 M1 及以上芯片；DMG 尚未公证，首次启动需清除 Gatekeeper 隔离。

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

- Swift 进程内 MLX 推理引擎，单个约 50 MB DMG，无需 Python
- 常驻 OpenAI 兼容 API，另兼容 Anthropic Messages 与 Ollama NDJSON 接口
- 支持文本 + 15 种 VLM 架构、连续批处理、分层 KV 缓存、投机解码与 LoRA
- 进程内语音转写与合成（/v1/audio/transcriptions、/v1/audio/speech）

## 适用场景

- 在 Mac 上本地运行模型并与 GUI 或 CLI 对话
- 把 Cursor、Claude Code、Codex 等客户端指向本地 API 使用
- 本地进行语音转写与语音合成
- 通过 Activity 面板查看推理瓶颈与硬件指标

## 场景标签

`推理引擎` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: macMLX runs local LLMs on Apple Silicon with a first-class native macOS
> L9: newcomers, a proper CLI for developers, and an always-on OpenAI-compatible
> L86: The OpenAI-compatible server runs on `http://localhost:8000/v1` whenever a

## 星数曲线

```mermaid
xychart-beta
    title "magicnight/Mac-MLX 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 85 --> 94
    line [86, 87, 88, 89, 90, 91, 92, 93, 92, 91, 92, 93, 93]
```

2026-11-22 86 → 2026-12-21 93（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7fb0bcdaeda5` · [字段定义](../../DATASET.md)*
