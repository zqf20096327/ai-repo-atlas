# dev-aly3n/aipager

⭐ 27 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dev-aly3n/aipager) · [官网](https://aipager.run) · 个人维护 · 中文 README

**在手机 Telegram 上远程控制本机 Claude Code 会话的工具**

aipager 是一个运行在用户自己电脑上的 Python 守护进程，把 Claude Code 终端会话接入 Telegram：用户在 Telegram 发送消息，由其注入到本机终端中的 Claude Code 会话；每个回合生成一张自编辑消息卡片，展示工具调用、上下文、成本与改动行。权限询问以按钮形式回流，支持 Ask/Auto/Full access 三种权限模式；可加入群组并为成员分配 owner/admin/user/read_only 角色，按角色限制可运行的工具与目录范围。依赖 Claude Code 与一个自建 Telegram bot，通过 hooks 与 dtach 保持会话存活，无需自建服务器或开放端口。提供 15 种界面语言与 Telegram Mini App 仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 消息实时注入 Claude Code 会话，回合中可插话
- 权限询问按钮化与 Ask/Auto/Full access 三种权限模式
- 群组协作：按角色控制工具权限与成员根目录
- 基于 dtach 的会话存活，关闭终端/SSH 断开不影响运行

## 适用场景

- 在外出时用手机继续操控家里电脑上的 Claude Code
- 团队共享一个 bot，按角色协作运行编码任务
- 在 VPS/NAS/树莓派上通过 Docker 跑远程会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22:  You write in Telegram. aipager types it into Claude Code on your computer, and one card edits itself as the turn r
> L121: Claude Code runs in a real terminal, inside `dtach`, so nobody has to keep a window open. Each step fires a hook t
> L125: Linux or macOS, any architecture. You need Claude Code, logged in on this computer, and a Telegram bot: create one

## 星数曲线

```mermaid
xychart-beta
    title "dev-aly3n/aipager 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 28
    line [22, 25, 27, 27]
```

2026-12-02 22 → 2027-01-01 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `20afb7b875f9` · [字段定义](../../DATASET.md)*
