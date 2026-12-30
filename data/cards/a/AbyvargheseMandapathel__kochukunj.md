# AbyvargheseMandapathel/kochukunj

⭐ 8 · Rust · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/AbyvargheseMandapathel/kochukunj) · [官网](https://kochukunj.com) · 个人维护

**在本地一个窗口集中运行多个 AI 编码代理的桌面客户端**

用 Rust/TypeScript 编写的桌面应用（Tauri 2，也可浏览器访问），把用户已有的编码代理 CLI（Claude Code、Codex、OpenCode、GitHub Copilot CLI 等）集中到一个窗口并排运行。每个代理有独立的会话、历史与工作区文件夹；支持 ACP 协议与 Claude Agent SDK 后端。数据存于本地 SQLite，无遥测。带策略引擎（允许/拒绝/需审批）、哈希链审计日志、紧急停止、MCP 连接器目录、代理间任务交接与 Android 手机端配对。状态为早期 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 Agent Client Protocol (ACP) 接入任意代理 CLI，含 Claude Agent SDK 后端
- 策略引擎与哈希链审计日志控制每次工具调用审批
- 约 250 个 MCP 服务器目录与一键 OAuth 连接
- 代理间任务交接、群聊协作与 Android 手机远程审批

## 适用场景

- 在同一个界面里管理多个编码代理并保留各自工作区
- 对代理的工具调用做逐项审批与审计
- 通过手机远程批准代理的敏感操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: KochuKunj lets you run the coding agents you already use (Claude Code, Codex, OpenCode, GitHub Copilot CLI and more
> L22: Everything is stored in a SQLite file on your machine, with no telemetry. KochuKunj itself makes only a few outboun
> L30: - **Bring your own CLI.** Any agent that speaks the Agent Client Protocol (ACP), plus a Claude Agent SDK backend th

## 星数曲线

```mermaid
xychart-beta
    title "AbyvargheseMandapathel/kochukunj 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-26 7 → 2026-12-30 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3ce58386f1d9` · [字段定义](../../DATASET.md)*
