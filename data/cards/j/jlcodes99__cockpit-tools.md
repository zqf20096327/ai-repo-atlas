# jlcodes99/cockpit-tools

⭐ 21,050 · Rust · 推送 2026-12-05 · [GitHub](https://github.com/jlcodes99/cockpit-tools) · [官网](https://github.com/jlcodes99/cockpit-tools#readme) · 个人维护 · 中文 README

**管理 18 种 AI IDE 账号的桌面工具：切号、配额监控与多开**

本地桌面工具，集中管理 Antigravity、Codex、GitHub Copilot、Windsurf、Cursor、Kiro、Grok CLI、CodeBuddy、Qoder、Trae、Zed、ZCode 等 AI IDE/CLI 的账号：提供 OAuth/Token/JSON 导入、一键切号并启动客户端、各平台配额与套餐查询、定时唤醒任务，以及应用多实例并行运行。内置 Rust 引擎提供 API 服务，兼容 Responses、Chat Completions、Claude、Gemini、Ollama 等协议。数据保存于本机 ~/.cockpit_tools，不依赖自建云端。官方支持 macOS、Windows、Linux。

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

- 支持 18 个 AI IDE/CLI 平台的账号导入与一键切号
- 各平台配额、套餐与重置时间的仪表盘监控
- 应用多开：独立用户目录、独立账号与生命周期管理
- 定时唤醒任务，提前触发配额重置周期

## 适用场景

- 同时持有多个 AI IDE 订阅账号，需要在客户端间快速切换
- 为不同项目并行运行多个绑定不同账号的 IDE 实例
- 监控各平台剩余配额与重置时间

## 场景标签

 · 领域:开发工具/AI IDE 账号管理

## 证据(README 行号)

> L10: 一款**通用的 AI IDE 账号管理工具**，目前支持 **Antigravity IDE**、**Codex**、**GitHub Copilot**、**Windsurf**、**Kiro**、**Cursor**、**Gr
> L12: > 本工具旨在帮助用户高效管理多个 AI IDE 账号，支持一键切换、配额监控、自动唤醒与应用多开并行运行，助您充分利用不同账号的资源。
> L90: - **API 服务**：统一由宿主内的 Rust 引擎运行，支持 Responses HTTP/SSE/WebSocket、上下文压缩及 Chat Completions、Claude、Gemini、Ollama 协议兼容。旧 

## 星数曲线

```mermaid
xychart-beta
    title "jlcodes99/cockpit-tools 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 19130 --> 21224
    line [19304, 19817, 19878, 19901, 19932, 19960, 19983, 20009, 20043, 20079, 20115, 20159, 20209, 20251, 20281, 20338, 20469, 20559, 20633, 20675, 20727, 20784, 20876, 20934, 20994, 21024, 21050]
```

2026-11-07 19,304 → 2026-12-07 21,050（+1,746）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `32840ac325f9` · [字段定义](../../DATASET.md)*
