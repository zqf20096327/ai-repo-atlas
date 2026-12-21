# guan-ops/Agent-Signal-Bar

⭐ 74 · Swift · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/guan-ops/Agent-Signal-Bar) · [官网](https://agentsignalbar.app) · 个人维护 · 中文 README

**给 AI Agent 用户的状态信号灯：菜单栏查看运行状态**

本地优先的 macOS 应用，把本机 AI Agent（Codex、Claude Code、自定义脚本）的活动转成菜单栏与桌面悬浮的红黄绿信号灯。核心机制是从已知本地会话日志自动检测 Codex 活动（覆盖 Desktop/CLI/VS Code/Xcode/IDEA），无需 hook；可选 hooks、内置 CLI 或 JSON 事件上报权限请求、失败等状态，且红黄状态优先聚合不被普通事件掩盖。提供配额、token 用量与成本估算视图，17 种货币换算；无账号与后端服务。要求 macOS 14+，当前 GitHub 构建为 ad-hoc 签名、未公证。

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

- 从本地 Codex 会话日志自动检测活动，无需 hook
- 红/黄状态优先的多会话聚合，权限与失败不被掩盖
- 内置 CLI 与 JSON 适配器支持自定义 Agent 接入
- Codex 配额、token 用量与成本估算视图

## 适用场景

- 不切回终端即可知道 Agent 是否完成或卡住
- 及时收到权限请求与失败的红灯提醒
- 查看 Codex 用量、配额与成本估算

## 场景标签

 · 领域:开发者工具/Agent 状态监控

## 证据(README 行号)

> L5:  Know when your AI agent is working, finished, blocked, or waiting for you—without switching back to the terminal.
> L23: Agent Signal Bar turns local AI-agent activity into a simple traffic-light language in your macOS menu bar and an o
> L126: - Agent activity is detected from known local Codex logs or local hook, CLI, and JSON state.

## 星数曲线

```mermaid
xychart-beta
    title "guan-ops/Agent-Signal-Bar 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-21"]
    y-axis "stars" 70 --> 75
    line [71, 72, 73, 74, 74]
```

2026-11-22 71 → 2026-12-21 74（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6c0dcd170eae` · [字段定义](../../DATASET.md)*
