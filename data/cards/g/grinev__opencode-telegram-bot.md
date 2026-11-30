# grinev/opencode-telegram-bot

⭐ 1,382 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**开发者用 Telegram 远程操控本机 OpenCode AI 编程任务**

运行于本地的 OpenCode CLI 的 Telegram 客户端：从手机发送编程任务、实时查看进度与子代理活动、切换模型与 Plan/Build 模式、管理会话与 git worktree。通信仅经本机 OpenCode API 与 Telegram Bot API，不开放端口；带用户 ID 白名单、语音消息转写（Whisper 兼容 API）、文件收发、定时任务与消息队列。支持 V1/V2 版本、14 种界面语言、Docker 与 systemd 部署。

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

- 远程下发任务并实时跟踪会话、子代理与上下文用量
- 聊天内切换模型（按 provider 浏览）与 Agent 模式
- 语音消息经 Whisper 兼容 API 转写为提示词
- 严格用户 ID 白名单，无开放端口

## 适用场景

- 出门在外时用手机继续跑本机上的 AI 编程任务
- 后台任务回复/提问时通过 Telegram 通知及时响应
- 定时或批量调度编码提示词任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1272 --> 1392
    line [1291, 1294, 1296, 1306, 1319, 1325, 1282, 1345, 1349, 1351, 1353, 1355, 1356, 1359, 1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1382]
```

2026-10-28 1,291 → 2026-11-30 1,382（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aed4ccc558eb` · [字段定义](../../DATASET.md)*
