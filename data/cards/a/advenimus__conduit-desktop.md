# advenimus/conduit-desktop

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/advenimus/conduit-desktop) · [官网](https://conduitdesktop.com) · 组织维护

**给运维/开发者的跨平台远程连接管理器，内置 MCP 供 agent 操作基础设施**

Conduit 是一个桌面端连接管理器，将 SSH、RDP、VNC 和 web 会话集中在一个窗口，提供标签页、分屏终端、凭据保险库（密码/SSH 密钥/一次性码）、多保险库隔离与锁定、手机配对远程审批等功能，可从 Devolutions Remote Desktop Manager 导入连接。AI 部分通过内置 MCP 服务器让 Claude Code 或 Codex 使用用户自己的账号驱动会话：审批模式分 Ask/Ask for changes/Full auto 三档，高风险命令需再次确认，支持保存聊天、记忆、定时聊天，Pro/Team 支持在 iPhone/iPad 上远程响应审批。所有连接管理功能无需 AI 订阅即可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集中管理 SSH、RDP、VNC、web 会话，支持标签页与分屏
- 内置 MCP 服务器，可接入 Claude Code/Codex 等外部 agent
- 三级审批模式，rm 等高风险命令强制再次确认
- 凭据保险库加密存储，支持多保险库锁定与个人保险库同步

## 适用场景

- 在一个窗口里管理大量服务器的 SSH/RDP/VNC 连接
- 让 Claude Code 在受控审批下检查磁盘、清理日志等运维任务
- 离开工位时用 iPhone 批准或接管 agent 的操作
- 团队隔离共享凭据并按角色管理保险库

## 场景标签

 · 领域:开发者/运维工具

## 证据(README 行号)

> L30: Use tabs and split panes to work across servers. A connection manager, terminal, browser and credential vault are a
> L43: Install and sign in to Claude Code or Codex on your computer. Desktop chats work on every plan. The agent uses your

## 星数曲线

```mermaid
xychart-beta
    title "advenimus/conduit-desktop 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 26, 27, 28, 28]
```

2026-12-02 22 → 2027-01-01 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e38cfaa8a347` · [字段定义](../../DATASET.md)*
