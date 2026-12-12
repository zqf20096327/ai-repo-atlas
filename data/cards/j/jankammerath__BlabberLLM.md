# jankammerath/BlabberLLM

⭐ 4 · Rust · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/jankammerath/BlabberLLM) · 个人维护

**GNOME 原生 GTK4 的 Rust LLM 聊天客户端**

用 Rust 编写的 GTK4 & Libadwaita 桌面聊天客户端，为 Debian 13 / GNOME 设计，同时支持 Windows 与 macOS。支持配置 Claude、Gemini、Grok、OpenAI、OpenRouter、Ollama 多家服务的端点与 API key，每家可建多个账户；支持自定义 Agent（系统提示词、默认模型、shell 工具）、流式 Markdown 输出、聊天历史侧栏。附带可选的本地 shell 工具，带审批策略与危险命令检测，支持 sudo/pkexec/UAC 提权。未签名的 macOS/Windows 包需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商多账户配置：Claude/Gemini/Grok/OpenAI/OpenRouter/Ollama
- 可复用 Agent：自定义系统提示词、默认模型与 shell 工具设置
- 本地 shell 工具带审批策略与危险命令检测，支持三种平台提权
- Linux/macOS/Windows 原生安装包（.deb/.rpm/.dmg/.msi/.zip）

## 适用场景

- 在 GNOME 桌面上与云端及本地 Ollama 模型对话
- 为个人/工作等不同账户分别配置同一服务商的接入
- 让模型在受控审批下执行本地 shell 命令

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A lightweight, native GTK4 & Libadwaita LLM chat client, written in Rust. Designed to look and feel at home on Debia
> L75: - **Multi-Provider & Multi-Account Support**: Configure endpoints and API keys for **Claude**, **Gemini**, **Grok**
> L146: - `src/llm.rs` — Streaming HTTP client (`ureq` with `rustls`) and multi-turn tool-use loop for Claude, Gemini, Gro

## 星数曲线

```mermaid
xychart-beta
    title "jankammerath/BlabberLLM 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4196286abf03` · [字段定义](../../DATASET.md)*
