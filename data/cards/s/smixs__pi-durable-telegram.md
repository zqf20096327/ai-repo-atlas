# smixs/pi-durable-telegram

⭐ 63 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/smixs/pi-durable-telegram) · [官网](https://github.com/smixs/pi-durable-telegram#readme) · 个人维护

**把 pi 编码 agent 常驻服务器，经 Telegram 对话与它交互**

在 Linux 服务器上以 systemd 用户服务形式常驻的 pi-durable 守护进程，通过长轮询 Telegram Bot API 收发消息，用户在 Telegram 中与 pi agent 对话。对话、队列与投递检查点存入 SQLite，崩溃或重启后在有界重试策略内恢复。提供 Web 搜索、MCP、技能、提醒等可开关插件，允许的 Telegram 账户白名单控制访问。需 Node.js 22.19+，可用订阅或 API key 付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 崩溃/重启后对话、队列与检查点持久恢复（SQLite 存储）
- 支持文本、图片、PDF、语音消息输入与文件回传
- 插件机制：Web 搜索、MCP、Skills、Helpers、提醒、审批
- 无需开放公网端口，agent 主动调用 Telegram Bot API

## 适用场景

- 手机上随时让服务器上的 agent 查看日志、排查磁盘或站点问题
- 发照片或语音让 agent 读取并处理
- 关闭笔记本后回来仍能在聊天里拿到答案

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L169: A daemon on pi-durable (`@earendil-works/pi-durable`)
> L170: that long-polls the Telegram Bot API. One durable conversation per allowed private chat, stored in SQLite. Tools:
> L171: `bash`, `read`, `write`, `edit` and `telegram_send_file`. It shares pi's login and runs as a systemd user service 

## 星数曲线

```mermaid
xychart-beta
    title "smixs/pi-durable-telegram 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 46 --> 64
    line [47, 48, 49, 50, 51, 53, 56, 57, 58, 59, 60, 61, 62, 63, 63]
```

2026-11-11 47 → 2026-12-10 63（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b314fb6fd5f8` · [字段定义](../../DATASET.md)*
