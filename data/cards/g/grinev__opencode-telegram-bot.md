# grinev/opencode-telegram-bot

⭐ 1,394 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**通过 Telegram 手机端远程运行与监控 OpenCode 编码任务**

运行在本地机器上的 Telegram 机器人，作为 OpenCode CLI 的移动客户端：发送编码任务、实时监控进度、切换模型、管理会话与 worktree、处理交互问答与权限确认。功能覆盖定时任务、消息队列、语音转写（经 Whisper 兼容 API）、文件与图片收发、成本与上下文查看。安全机制为用户 ID 白名单，无开放端口。通过 npx 或 npm 全局安装运行，支持 Docker 部署，界面支持 14 种语言。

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

- 远程发送提示并接收含代码文件的完整结果，支持会话管理
- 实时状态：固定消息显示项目、模型、上下文用量与变更文件
- 语音消息经 Whisper 兼容 API 转写为提示
- 严格用户 ID 白名单，仅连接本地 OpenCode 服务与 Telegram Bot API

## 适用场景

- 在手机上远程给本地 OpenCode 发起并监控编码任务
- 定时或周期性执行编码提示
- 通过语音消息下发任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1271 --> 1405
    line [1282, 1345, 1349, 1351, 1353, 1355, 1356, 1359, 1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394]
```

2026-11-07 1,282 → 2026-12-07 1,394（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4e6b0bc5bf3c` · [字段定义](../../DATASET.md)*
