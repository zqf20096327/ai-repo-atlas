# grinev/opencode-telegram-bot

⭐ 1,411 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · [官网](https://opencode-telegram.github.io/) · 个人维护

**OpenCode 的 Telegram 移动客户端：手机端运行与监控本地 AI 编码任务**

运行在本机的 OpenCode CLI Telegram 客户端，通过连接本地 OpenCode 服务器与 Telegram Bot API 工作，不开端口不暴露 API。功能覆盖远程发送编码任务、会话与项目管理、实时状态跟踪、模型切换、Plan/Build 模式切换、语音消息转写（Whisper 兼容 API）、文件附件、定时任务、消息队列与 git worktree 切换；带用户 ID 白名单与 14 种界面语言，支持 Docker 部署，依赖 Node.js 22.14+ 与 OpenCode。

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

- 通过 Telegram 远程发送/监控编码任务，结果代码以文件形式回传
- 会话、项目、worktree、模型、MCP 服务器与自定义命令的聊天内管理
- 语音消息转写（Whisper 兼容 API）与可选语音回复
- 用户 ID 白名单安全机制，本地通信不开端口

## 适用场景

- 外出时用手机远程派发和跟进本地机器上的 AI 编码任务
- 在聊天里切换模型、切换 worktree、管理多个会话
- 用定时任务让编码代理按计划执行提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L36: - **Model switching** — pick models from OpenCode favorites and recent history directly in the chat (favorites are 

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1379 --> 1412
    line [1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1407, 1409, 1408, 1407, 1408, 1407, 1409, 1410, 1410]
```

2026-11-28 1,381 → 2026-12-27 1,410（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `736f7f2bb07f` · [字段定义](../../DATASET.md)*
