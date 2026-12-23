# Vitali115/Cadrega

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Vitali115/Cadrega) · [官网](https://cadrega.ai) · 个人维护

**给编码 Agent 用的 macOS 桌面工作台：多 Provider 会话与工作工具**

一个面向编码 Agent 的桌面工作区应用。一条会话可在 Codex、Claude Code、Grok、Meta Code、Antigravity、OpenCode 六个 Provider 的原生会话间切换，每个 Provider 通过其自带 CLI/SDK 登录，切换时不粘贴上下文，Agent 按需经只读 cadrega-history 命令读取历史并做密钥脱敏。配套终端、内置浏览器、Canvas、Spazio 页面、文件审查、Git 检查点分叉、PR、Bots/Routines。本地 Node Core 管理会话、审批与 SQLite 持久化；macOS 旗舰版为 Rust/GPUI 原生壳，Windows/Linux 为实验性 Electron 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六 Provider 原生会话，切换不回放 transcript，历史按需只读查询
- macOS Rust/GPUI on Metal 原生壳，Electron 仅作按需 helper
- 本地 Node Core：审批、MCP 服务器、SQLite 日志、回环认证端点
- 终端、浏览器、Canvas、PR、检查点分叉、Wallet 凭据代理等配套工具

## 适用场景

- 在同一个工作区里同时使用多个编码 Agent 并保留一条连续会话
- 给 Agent 配套终端、浏览器与文件审查等本地工作工具
- 凭据经 Wallet 代理连接外部服务，不让 Provider 持有凭据
- 在 Windows/Linux 上以实验性 Electron 桌面或 headless Core 运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Cadrega is a desktop workspace for coding agents. One conversation can move between native Codex, Claude Code, Grok,
> L19: - **Local first.** A local Node Core owns provider sessions, approvals and persistence in a SQLite journal, behind 
> L25: - **Multi-provider Core.** Turn admission, provider sessions, approvals, MCP servers for agents and SQLite persiste

## 星数曲线

```mermaid
xychart-beta
    title "Vitali115/Cadrega 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7ce9b76407f4` · [字段定义](../../DATASET.md)*
