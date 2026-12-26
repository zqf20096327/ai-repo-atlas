# xiaomoBoy/pi-durable-assistant

⭐ 58 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/xiaomoBoy/pi-durable-assistant) · 个人维护 · 中文 README

**给个人用户的可自托管持久化 Agent：重启恢复任务**

基于 Pi Durable 构建的个人 AI Agent 服务，以 Node.js 22 + SQLite + Docker Compose 运行，提供浏览器 Web UI、任务中心与 SSE 状态同步。核心机制为检查点与 SQLite 持久化，进程重启后可恢复进行中的任务；支持前后台子 Agent、定时计划任务、跨会话长期记忆（需任务中心批准）、只读 Obsidian 笔记检索，以及可选的 Webhook/飞书通知与微信 iLink 通道。README 标明为个人单用户实验性项目，生产部署需自行配置 HTTPS、访问控制与备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 检查点 + SQLite 持久化，进程重启后恢复任务
- 前后台子 Agent 与可暂停/恢复的定时计划任务
- 需批准的跨会话长期记忆与技能机制
- 可选微信 iLink 文字/语音收发与 Webhook/飞书通知

## 适用场景

- 自托管一个能跑长时后台任务的个人 Agent
- 通过微信随时与自己的 Agent 收发消息
- 让 Agent 定时执行重复任务并主动通知结果

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **可自托管的持久化 AI Agent（Durable AI Assistant）**：基于 Pi Durable 构建，支持进程崩溃后恢复任务、长期后台执行、Subagents、多会话 Web UI、定时任务和可选的微信 iLin
> L25: |Durable Agent / 断点恢复|检查点、SQLite 持久化、进程重启后恢复可恢复的任务|
> L66: 支持 `openai-completions`、`openai-responses` 和 `anthropic-messages` API 类型。兼容性取决于实际模型/服务商；模型费用由外部服务商或中转平台收取。请查看 配置说明 

## 星数曲线

```mermaid
xychart-beta
    title "xiaomoBoy/pi-durable-assistant 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-24", "2026-12-26"]
    y-axis "stars" 53 --> 59
    line [55, 54, 55, 56, 57, 58, 58]
```

2026-11-27 55 → 2026-12-26 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2e01f5fbab62` · [字段定义](../../DATASET.md)*
