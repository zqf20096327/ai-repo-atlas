# jlcodes99/cockpit-tools

⭐ 21,245 · Rust · 推送 2026-12-10 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**给多账号 AI IDE 用户的一站式账号切换与配额管理工具**

本地桌面工具，统一管理多款 AI IDE 与 CLI 的账号：覆盖 Antigravity、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy（含 CN）、Qoder、Trae 套件、Zed、ZCode 等 20 个客户端。核心机制包括 OAuth/Token/JSON 多方式账号导入、按各客户端真实落盘规则写回的切号注入、应用多实例并行运行（独立用户目录与启动参数）、配额用量监控与重置时间展示，以及定时唤醒任务触发配额重置周期。Codex 另提供由 Rust 引擎承载的本地 API 服务，支持 Responses/Claude/Gemini/Ollama 协议兼容与账号池。支持 macOS/Windows/Linux 与 18 种语言。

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

- 20 个 AI IDE/CLI 平台的账号导入、切号与配额监控
- 多账号多实例并行运行，实例独立配置与生命周期管理
- 定时唤醒任务提前触发配额重置周期
- Codex 本地 API 服务支持 Responses/Claude/Gemini/Ollama 协议兼容

## 适用场景

- 同一工具的多个账号按项目并行使用并独立管理实例
- 在仪表盘统一查看各平台剩余配额与重置时间
- 多设备或多成员之间导入导出账号凭据

## 场景标签

 · 领域:开发者工具/AI IDE 账号管理

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L12: > 本工具旨在帮助用户高效管理多个 AI IDE 账号，支持一键切换、配额监控、自动唤醒与应用多开并行运行，助您充分利用不同账号的资源。
> L92: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 19801 --> 21376
    line [19932, 19960, 19983, 20009, 20043, 20079, 20115, 20159, 20209, 20251, 20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050, 21115, 21245, 21245]
```

2026-11-12 19,932 → 2026-12-11 21,245（+1,313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c04cd738102a` · [字段定义](../../DATASET.md)*
