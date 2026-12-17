# jlcodes99/cockpit-tools

⭐ 21,704 · Rust · 推送 2026-12-16 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**给 AI IDE 用户的工具：统一管理多款 AI 编程工具的多账号、配额与多开实例**

一款通用 AI IDE 账号管理工具，支持 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、Qoder、Trae、Zed 等 20 个平台，提供一键切号、OAuth/Token/JSON 多种账号导入、配额监控、定时唤醒任务与应用多开。内置仪表盘展示各平台账号状态与配额重置时间；Codex 部分包含 Rust 引擎实现的本地 API 服务，兼容 Responses、Chat Completions、Claude、Gemini、Ollama 协议，并提供账号池兜底与上下文续接。官方支持 macOS、Windows、Linux，界面提供 18 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,78 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 支持 20 个 AI IDE/CLI 平台的账号导入、切号与配额监控
- 多账号多实例并行运行，各实例独立配置目录
- Codex 本地 API 服务由 Rust 引擎实现，兼容多种协议
- 定时唤醒任务与运行中自动切号

## 适用场景

- 管理多个 AI 编程工具的账号并查看配额使用情况
- 同一台机器上多开 AI IDE 实例分别处理不同项目
- 账号配额用尽时自动切换到池内其他账号继续任务

## 场景标签

 · 领域:开发者工具/AI 工具管理

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L12: > 本工具旨在帮助用户高效管理多个 AI IDE 账号，支持一键切换、配额监控、自动唤醒与应用多开并行运行，助您充分利用不同账号的资源。
> L93: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 19917 --> 21866
    line [20079, 20115, 20159, 20209, 20251, 20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704]
```

2026-11-18 20,079 → 2026-12-17 21,704（+1,625）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 low · 依据 README sha `bf7c08d5a13a` · [字段定义](../../DATASET.md)*
