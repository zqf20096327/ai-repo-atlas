# magicnight/Mac-MLX

⭐ 91 · Swift · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/magicnight/Mac-MLX) · [官网](https://macmlx.app/) · 个人维护

**给 Mac 用户的本地 LLM 运行工具：原生 SwiftUI 应用+CLI+常驻 API**

基于 Apple MLX 的本地 LLM 推理应用，提供 SwiftUI 桌面端、macmlx CLI 和常驻 OpenAI 兼容 API 三种使用方式。功能覆盖模型下载（断点续传、HuggingFace 镜像）、对话聊天、语音转写/合成、结构化输出、工具调用、连续批处理与 KV 缓存。要求 macOS 14.0+ 与 Apple Silicon 芯片，无需 Python；DMG 未公证，首次启动需手动清除 Gatekeeper 隔离。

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

- OpenAI/Anthropic/Ollama 三种 API 形状的常驻本地服务器
- 纯 Swift 进程内 MLX 引擎，支持文本+15 种 VLM 架构与 LoRA
- 接入 Codex 与 Claude Code（Responses/Anthropic Messages 端点）
- 语音转写与合成在进程内通过 mlx-audio-swift 完成

## 适用场景

- 在 Apple Silicon 上无需云端跑本地模型对话与 OCR
- 把 Cursor/Cline/Zed 等客户端指向本地 /v1 端点
- 让 Codex 或 Claude Code 调用本地模型完成工具调用

## 场景标签

`推理引擎` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: macMLX runs local LLMs on Apple Silicon with a first-class native macOS
> L63: - **API** — always-on OpenAI-compatible server plus the OpenAI Responses API (`/v1/responses`, stateless — Codex ru

## 星数曲线

```mermaid
xychart-beta
    title "magicnight/Mac-MLX 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 84 --> 94
    line [85, 86, 87, 88, 89, 90, 91, 92, 93, 92, 91, 91]
```

2026-11-18 85 → 2026-12-17 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f7552754c2fe` · [字段定义](../../DATASET.md)*
