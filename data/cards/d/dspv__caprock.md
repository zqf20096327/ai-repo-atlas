# dspv/caprock

⭐ 70 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**开发者在单应用中并行运行和追踪多个编码 Agent 及成本**

本地优先的桌面应用（macOS/Windows/Linux），把 Claude Code、Codex、OpenCode、Gemini CLI 等编码 Agent 的会话集中到一个界面：每个 Agent 占一个终端标签，支持按 git worktree 分屏；显示哪些会话在等待批准，可从应用、通知、菜单栏或手机答复；按 API 牌价估算每个仓库的花费并提示计划额度；Pipeline 视图跟踪每个 PR 的检查结果与 Agent 花费。含 MCP 服务器、Claude Code 插件、会话历史搜索（绕过 30 天清理）、Telegram 集成与 Teams 版（5 人内免费）。Apache-2.0，无账号无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多编码 Agent 并行运行：终端标签、分屏、git worktree、多账号切换
- 成本与额度追踪：按 API 牌价估算每仓库花费，接近 Claude/Codex 计划上限前预警
- PR 级流水线视图：检查失败可一键 Fix CI with agent
- caprock mcp 只读 MCP 服务器与 Claude Code 插件；会话数据本地存储

## 适用场景

- 同时跑多个编码 Agent，集中查看哪些会话在等我批准
- 按仓库统计 Agent 花费，避免超出订阅计划额度
- 跟踪每个 PR 从 Agent 到发布的检查与花费
- 从手机或 Telegram 远程答复 Agent 的权限请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L154: > **TL;DR:** Caprock is a free, open-source desktop app that brings Claude Code, Codex, OpenCode and Gemini CLI se
> L159: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks
> L245: - **Your agents can ask it.** `caprock mcp` lets Claude Code, Codex or any MCP

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 50 --> 71
    line [51, 53, 54, 57, 56, 59, 63, 64, 65, 66, 67, 68, 70]
```

2026-11-25 51 → 2026-12-24 70（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `992f4c701b6f` · [字段定义](../../DATASET.md)*
