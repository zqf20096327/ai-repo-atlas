# jlcodes99/cockpit-tools

⭐ 22,707 · Rust · 推送 2026-12-25 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**多款 AI IDE/CLI 的多账号管理与切换工具**

面向同时使用多款 AI 编程工具的用户，统一管理 20 个左右受支持平台（Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、Qoder、Trae、Zed 等）的账号：一键切换、配额监控、定时唤醒、应用多开与实例生命周期控制，并提供 18 种界面语言与 macOS/Windows/Linux 支持。Codex 部分额外包含本地 API 服务（Rust 引擎）、账号池轮转、ChatGPT 官方授权绑定与语音转写反代等网关能力。安装方式在 README 后半部分给出（安装包/brew 等）。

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

- 支持约 20 个 AI IDE/CLI 平台的账号导入、切号注入与配额监控
- 各平台应用多开：独立用户目录、参数隔离、并行项目与批量启停
- Codex API 服务基于 Rust 引擎，兼容 Responses、Chat Completions、Claude、Gemini、Ollama 协议
- 界面支持 18 种语言，覆盖 macOS、Windows、Linux

## 适用场景

- 同时持有多个 AI IDE 账号并需要在账号间快速切换
- 并行运行多个 AI IDE 实例处理不同项目
- 监控各账号的配额消耗、重置时间与套餐类型

## 场景标签

 · 领域:开发者工具/AI IDE 辅助工具

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L94: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 
> L179: ### 8. Grok CLI 账号管理

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20345 --> 22921
    line [20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21316, 21378, 21431, 21511, 21645, 21704, 21881, 21990, 22076, 22165, 22278, 22391, 22503, 22622, 22707]
```

2026-11-27 20,559 → 2026-12-26 22,707（+2,148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `088a482b6635` · [字段定义](../../DATASET.md)*
