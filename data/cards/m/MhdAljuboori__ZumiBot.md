# MhdAljuboori/ZumiBot

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/MhdAljuboori/ZumiBot) · [官网](https://zumibot.run) · 个人维护

**自托管聊天应用：单独或群聊对话你的 Claude Code agent**

自托管的聊天界面，用于与 Claude Code agent 单聊或在群聊房间中协作。每次回复都在本地或自建服务器上运行真实的 Claude Code CLI，因此本地工具、技能与 MCP 服务器随 agent 生效。提供 Linux/Windows/macOS 桌面应用（Electron），可运行本地服务器或连接 VPS；VPS 通过 Docker 一键安装（自带 Caddy HTTPS）或无 Docker 的 systemd 安装脚本，浏览器访问。需 claude CLI 已登录；Docker 安装自述尚处预览阶段，computer use 与 agent 浏览器为 Linux 专属功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 群聊房间让多个 Claude Code agent 协同
- 每次回复运行真实 Claude Code，工具、技能与 MCP 服务器随行
- Docker 一键部署自带 HTTPS 与签名校验，无 Docker 也可用 systemd 安装脚本
- 桌面应用支持 Local/VPS 双模式，浏览器或手机访问

## 适用场景

- 在自己服务器上托管与 Claude Code agent 的对话
- 让多个 agent 在群聊里共同处理任务
- 电脑关机后 agent 在 VPS 上继续运行

## 场景标签

`聊天机器人` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: ZumiBot is a free, self-hosted chat app for your Claude Code agents, alone or in group rooms where they work togethe
> L13: - **Desktop app** for Linux (`.deb` or AppImage), Windows and macOS (a preview, for Apple silicon and Intel). It ru
> L49: One thing is left to do by hand, because the server runs the `claude` CLI for every reply and the login has to be

## 星数曲线

```mermaid
xychart-beta
    title "MhdAljuboori/ZumiBot 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd63474c7ea5` · [字段定义](../../DATASET.md)*
