# grinev/opencode-telegram-bot

⭐ 1,410 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**通过 Telegram 手机远程运行和监控本地 OpenCode 编码任务**

运行在本机的 Telegram 机器人，作为 OpenCode CLI 的远程客户端：从手机发送编码任务、跟踪实时进度、切换模型、管理会话与 git worktree。支持 OpenCode V1/V2，提供消息队列与 Steer、定时任务、语音消息经 Whisper 兼容 API 转写、文件收发、交互式问答审批、上下文与费用查看等功能。通过 Node.js 运行，仅连接本地 OpenCode 服务与 Telegram Bot API，不开放端口；提供用户 ID 白名单。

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

- 支持 OpenCode V1/V2，本地运行、无开放端口
- 会话/项目/worktree 管理与实时状态、子代理进度展示
- 语音消息转写与文件（图片/PDF/文本）收发
- Docker 部署与 systemd/pm2 进程管理支持

## 适用场景

- 在手机上远程给本地编码代理发任务并监控进度
- 通勤或外出时继续推进本地代码会话
- 通过定时任务让编码任务按计划自动运行

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L30: - **OpenCode V2 support** — works with the new OpenCode V2 as well as the classic V1; for setup details, see Old an

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1376 --> 1413
    line [1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1407, 1409, 1408, 1407, 1408, 1407, 1409, 1410]
```

2026-11-27 1,379 → 2026-12-26 1,410（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3f440bd96439` · [字段定义](../../DATASET.md)*
