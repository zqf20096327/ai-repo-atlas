# jlcodes99/cockpit-tools

⭐ 22,391 · Rust · 推送 2026-12-22 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**为多 AI IDE 用户管理多账号、配额与多开实例的工具**

一款桌面端账号管理工具，支持 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、Qoder、Trae、Zed 等 20 个 AI IDE/CLI 平台的账号管理。核心机制包括 OAuth/Token/JSON 多种账号导入、一键切号注入并启动客户端、配额与套餐监控、定时唤醒任务，以及各客户端的多账号多实例并行运行。内置 Rust 引擎提供本地 API 服务，兼容 Responses、Chat Completions、Claude、Gemini、Ollama 协议。官方支持 macOS、Windows、Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,78 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 20 个 AI IDE/CLI 平台的统一账号管理、切号注入与配额监控
- 多账号多实例并行运行，实例独立目录与启动参数隔离
- 内置 Rust 引擎的本地 API 服务，兼容多种协议与账号池轮转
- 定时唤醒任务提前触发配额重置周期

## 适用场景

- 我有多个 Cursor/Copilot 账号，想一键切换并查看各账号剩余额度
- 需要同时多开 AI IDE 处理不同项目、绑定不同账号
- 想定时唤醒账号提前触发配额重置

## 场景标签

 · 领域:开发者工具/AI IDE 配套

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L12: > 本工具旨在帮助用户高效管理多个 AI IDE 账号，支持一键切换、配额监控、自动唤醒与应用多开并行运行，助您充分利用不同账号的资源。
> L94: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20070 --> 22602
    line [20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704, 21881, 21990, 22076, 22165, 22278, 22391]
```

2026-11-24 20,281 → 2026-12-23 22,391（+2,110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b09f47f6f6d7` · [字段定义](../../DATASET.md)*
