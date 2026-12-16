# grinev/opencode-telegram-bot

⭐ 1,405 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**在手机上通过 Telegram 远程运行与监控本地 OpenCode 编码任务的客户端**

运行于本机的 Telegram 机器人，作为 OpenCode CLI 的远程客户端：从手机发送编码任务提示、实时查看会话状态、切换模型、管理会话与项目、浏览文件并通过内联按钮回答 agent 提问与授权。仅与本机 OpenCode 服务器和 Telegram Bot API 通信，不开放端口，通过用户 ID 白名单限制访问。支持 V1/V2 两版 OpenCode、语音消息转写、定时任务、消息队列与 git worktree 切换，通过 npm 或 Docker 部署，需 Node.js 22.14+。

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

- 远程发送编码任务并实时监控会话、上下文用量与变更文件
- 聊天内按 provider 浏览并切换模型，支持 Plan/Build 模式切换
- 语音消息经 Whisper 兼容 API 转写为提示词
- 严格用户 ID 白名单，不开放端口或暴露 API

## 适用场景

- 离开电脑时用手机继续跟进本地 AI 编码任务
- 在手机上审批 agent 的提问与权限请求
- 为长期运行的任务设置定时与循环提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L87: > The bot connects to the local OpenCode API at `http://localhost:4096` by default. For OpenCode V2, see Old and Ne

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1359 --> 1409
    line [1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1405]
```

2026-11-17 1,363 → 2026-12-16 1,405（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `84f4864856a0` · [字段定义](../../DATASET.md)*
