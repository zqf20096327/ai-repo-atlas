# z1010223zero-pixel/telegram-muse-bridge

⭐ 16 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/z1010223zero-pixel/telegram-muse-bridge) · 个人维护 · 中文 README

**把 Meta Muse AI agent 接入 Telegram 的自托管桥接架构与脚本集**

提供一套可复用的架构、连接器、hook 模板与辅助脚本，让用户用自己创建的 Telegram bot 连接 Meta Muse AI agent；通过长轮询（getUpdates）替代 webhook 与公网服务器，配合 flock 队列保证并发安全，warm-wait 保持会话热态降低后续回复延迟，群聊中以零 token 预过滤未被 @ 的消息。部署方式是在 Muse 内发送指令让 agent 读取 AGENTS.md 自动配置，用户仅需在 @BotFather 建 bot 并填入 token。限制为每个 bot token 只能运行一个轮询实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零服务器长轮询，空轮询不唤醒 LLM、零 token 消耗
- warm-wait 热待（180s 空闲/600s 总预算）消除后续追问冷启动
- 多 bot 群聊零 token 预过滤 + ambient 上下文缓冲与跨 bot 交接
- notify.py 主动推送、metrics.py 端到端 P50/P95 延迟遥测与多模态媒体摄取

## 适用场景

- 让自己的 Meta Muse agent 在 Telegram 中主动回复消息与推送任务结果
- 在多 bot 群聊中只响应被 @ 的消息并携带上下文交接
- 在 Telegram 内完成工作流审批（同意/拒绝按钮）
- 将对话片段归档同步到 Notion、Obsidian 或自定义 webhook

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: > This repository shares a **reusable architecture, connector, hook templates, and helper scripts** for bridging Me
> L37: - **Zero-server long polling**: Polls Telegram via `getUpdates --timeout 25` on a 5-second hook interval. Empty pol

## 星数曲线

```mermaid
xychart-beta
    title "z1010223zero-pixel/telegram-muse-bridge 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 17
    line [3, 4, 5, 8, 10, 12, 14, 15, 16, 16]
```

2026-12-04 3 → 2026-12-27 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `42702cd298ab` · [字段定义](../../DATASET.md)*
