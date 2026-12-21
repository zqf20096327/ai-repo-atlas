# smixs/pi-durable-telegram

⭐ 68 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/smixs/pi-durable-telegram) · [官网](https://github.com/smixs/pi-durable-telegram#readme) · 个人维护

**让个人 pi agent 常驻服务器，通过 Telegram 对话交互**

基于 pi 编码代理与其 pi-durable 持久化引擎的 Telegram 网关：把运行在自有 Linux 服务器上的 agent 接入 Telegram 机器人，会话、入站队列与投递检查点存入 SQLite，崩溃或重启后在重试上限内恢复任务。用户可发送文本、图片、PDF、语音并接收带表格和按钮的回答；支持 /new、/stop、/compact、/status 等命令，插件机制提供搜索、MCP、技能、审批等扩展，未经允许的 Telegram 账号消息被忽略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 崩溃/重启后凭 SQLite 检查点恢复会话与队列，按重试上限续跑模型请求
- 支持文本、图片、PDF、语音输入，回答可含表格、清单与可点击按钮
- 内置插件机制：Web 搜索、MCP、Skills、Helpers、定时任务、风险步骤审批
- 仅应答白名单 Telegram 账号，其余消息不读取、不保存、不传给 AI

## 适用场景

- 外出时用手机 Telegram 查看和操作自己服务器上的 agent
- 丢给 agent 一张报错截图或 PDF 让它读取并回答
- 长任务跑着时离开电脑，回来在聊天里取结果

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **Your own AI agent that lives on your server and answers you in Telegram.**
> L17: Built on pi, an open-source coding agent, and its new durable engine
> L20: **How it differs from plain pi.** When plain pi dies, you restart it, find the session and say "continue". pi-durab

## 星数曲线

```mermaid
xychart-beta
    title "smixs/pi-durable-telegram 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 50 --> 69
    line [51, 53, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 68, 68]
```

2026-11-22 51 → 2026-12-21 68（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2203375d4e5e` · [字段定义](../../DATASET.md)*
