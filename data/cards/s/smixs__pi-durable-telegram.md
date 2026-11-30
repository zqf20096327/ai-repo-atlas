# smixs/pi-durable-telegram

⭐ 57 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/smixs/pi-durable-telegram) · [官网](https://github.com/smixs/pi-durable-telegram#readme) · 个人维护

**服务器上常驻的 pi 持久化 Agent，经 Telegram 对话**

在用户自己的 Linux 服务器上运行 pi-durable 守护进程，长轮询 Telegram Bot API，让用户通过私聊向服务器上的 pi 编码 Agent 下发文本、图片、PDF、语音等任务并收回回答。对话、队列与投递检查点存于 SQLite，崩溃或重启后在有界重试策略内恢复，忙时消息排队。提供 curl 一键脚本与 npm 全局安装，内置搜索、MCP、技能、辅助 Agent、定时任务等可选插件；支持多模型登录与团队多人分别私聊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 崩溃/重启后按有界重试恢复持久任务，会话存于 SQLite
- Telegram 私聊入口，支持文件回传、按钮交互与 /stop /compact 等命令
- 插件机制：Web 搜索、MCP、Skills、辅助 Agent、定时提醒（默认关闭）
- 仅允许白名单 Telegram 账号访问，数据留在自有服务器

## 适用场景

- 在外面用手机让服务器上的 Agent 排查宕机或磁盘问题
- 发送错误截图或语音让 Agent 读取并处理
- 长时间任务离开后回来在聊天中取回结果

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Your own AI agent that lives on your server and answers you in Telegram.**
> L75: Your message goes to Telegram, the agent on your server picks it up, thinks, uses its tools and types the answer ba
> L169: that long-polls the Telegram Bot API. One durable conversation per allowed private chat, stored in SQLite. Tools:

## 星数曲线

```mermaid
xychart-beta
    title "smixs/pi-durable-telegram 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 24 --> 60
    line [37, 38, 39, 42, 43, 27, 47, 48, 49, 50, 51, 53, 56, 57, 57]
```

2026-10-28 37 → 2026-11-30 57（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `58189eee7676` · [字段定义](../../DATASET.md)*
