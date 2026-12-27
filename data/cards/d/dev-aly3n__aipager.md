# dev-aly3n/aipager

⭐ 25 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dev-aly3n/aipager) · [官网](https://aipager.run) · 个人维护

**在 Telegram 手机端远程操控本机 Claude Code 会话**

在用户自己的电脑上运行守护进程，通过 Telegram Bot 传递消息与 Claude Code 终端会话交互：每轮生成一张自编辑卡片展示工具调用、成本与改动，支持回合中插入消息、按钮式权限应答、Ask/Auto/Full access 三种权限模式、群组协作（成员角色与目录隔离）、15 种界面语言及 Mini App 仪表盘。会话运行于 dtach 中，终端关闭后仍存活；无中间服务器，不开放端口。支持 curl/uv/pipx/Homebrew/Nix/Snap/Docker 安装，需本机已登录 Claude Code 及自建 Telegram Bot。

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

- 每轮一张自编辑卡片，实时显示工具调用、上下文、成本与改动
- 群组协作：owner/admin/user/read_only 四种角色与目录隔离，操作入审计日志
- dtach 会话持久化，终端关闭或 SSH 断开后继续运行
- 三种权限模式（/mode）随时切换，权限提示按钮化应答

## 适用场景

- 离开电脑时用手机跟进并指挥 Claude Code 任务
- 团队群内共享 Claude Code 会话并按角色控制权限
- 在 VPS/NAS/树莓派上以 Docker 方式托管会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L22:  You write in Telegram. aipager types it into Claude Code on your computer, and one card edits itself as the turn r
> L121: Claude Code runs in a real terminal, inside `dtach`, so nobody has to keep a window open. Each step fires a hook t
> L125: Linux or macOS, any architecture. You need Claude Code, logged in on this computer, and a Telegram bot: create one

## 星数曲线

```mermaid
xychart-beta
    title "dev-aly3n/aipager 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-10", "2026-12-27"]
    y-axis "stars" 20 --> 26
    line [21, 22, 25, 25]
```

2026-11-28 21 → 2026-12-27 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `27478d233c2f` · [字段定义](../../DATASET.md)*
