# grinev/opencode-telegram-bot

⭐ 1,404 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**给开发者的 OpenCode Telegram 移动端：手机上远程运行与监控 AI 编码任务**

运行在本地机器上的 Telegram 客户端，连接本地 OpenCode CLI/服务器，用户通过手机发送编码提示、查看实时状态、切换模型与 Plan/Build 模式、管理会话与 git worktree、审批权限问答、发送文件附件与语音（经 Whisper 兼容 API 转写）。通信仅经 Telegram Bot API 与本地 OpenCode API，无开放端口；采用用户 ID 白名单控制访问。通过 npm/npx 运行，Node.js 22.14+，提供 Docker 部署与 14 种界面语言。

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

- 从 Telegram 远程发送提示并接收代码结果，支持 OpenCode V1/V2
- 实时状态：项目/worktree、模型、上下文用量、变更文件、子代理进度
- 语音消息转写（Whisper 兼容 API）与文件/PDF/图片附件发送
- 用户 ID 白名单与无开放端口的本地运行方式

## 适用场景

- 在手机上远程下发和监控本地机器上的 AI 编码任务
- 会话中断后继续任务、排队消息或用 /goal 设定目标自动推进
- 浏览并运行 OpenCode 的自定义命令、skills 与 MCP 服务器
- 定时/周期性运行编码提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L30: - **OpenCode V2 support** — works with the new OpenCode V2 as well as the classic V1; for setup details, see Old an

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1351 --> 1404
    line [1355, 1356, 1359, 1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400]
```

2026-11-13 1,355 → 2026-12-12 1,400（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9476b2c917ba` · [字段定义](../../DATASET.md)*
