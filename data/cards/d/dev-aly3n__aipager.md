# dev-aly3n/aipager

⭐ 25 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dev-aly3n/aipager) · [官网](https://aipager.run) · 个人维护 · 中文 README

**通过 Telegram 在手机上远程操控本机 Claude Code 会话**

aipager 在用户自己的计算机上运行一个守护进程，把 Telegram 消息键入本地终端里的 Claude Code 会话，并以自编辑消息卡片实时回显工具调用、上下文、成本与改动行。支持回合中插话、权限询问按钮化应答、Ask/Auto/Full access 三种权限模式、群组内按 owner/admin/user/read_only 角色执行并限制成员目录范围。会话运行于 dtach 之内，关闭终端或重启守护进程后继续存活；无中间服务器、无需开放端口。安装需要已登录的 Claude Code 与自建 Telegram bot。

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

- 每回合一张自编辑卡片，展示工具调用、上下文、成本与改动行
- 权限询问按钮化，三种权限模式（Ask/Auto/Full access）可 /mode 随时切换
- 群组协作：按角色执行、成员目录隔离、审计日志
- 会话运行于 dtach，关闭终端/SSH 断开/守护进程重启后持续运行

## 适用场景

- 出门在外用手机跟进和干预家里电脑上运行的 Claude Code 会话
- 团队共用一个 bot 群组，按角色协作审批 Claude 的操作
- 在 VPS/NAS/树莓派上以 Docker 跑 Claude Code 并远程管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22:  You write in Telegram. aipager types it into Claude Code on your computer, and one card edits itself as the turn r
> L121: Claude Code runs in a real terminal, inside `dtach`, so nobody has to keep a window open. Each step fires a hook t
> L36: 💬 Ask, 🤖 Auto (the default for new sessions) and 🔓 Full access, set per session and switched any time with `/mode`.

## 星数曲线

```mermaid
xychart-beta
    title "dev-aly3n/aipager 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-10", "2026-12-24"]
    y-axis "stars" 20 --> 26
    line [21, 22, 25, 25]
```

2026-11-25 21 → 2026-12-24 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c710cb8f24e2` · [字段定义](../../DATASET.md)*
