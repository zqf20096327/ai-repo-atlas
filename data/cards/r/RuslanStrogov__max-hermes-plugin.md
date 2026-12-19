# RuslanStrogov/max-hermes-plugin

⭐ 10 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/RuslanStrogov/max-hermes-plugin) · 个人维护

**将 MAX Messenger 机器人接入 Hermes Agent 的平台插件**

面向 Hermes Agent 的原生平台插件，通过 MAX Bot API 把 MAX Messenger 机器人连接到 AI 代理：接收用户消息传给 Hermes 并回发响应，支持 webhook 与 Long Polling、斜杠命令菜单、内联键盘、Markdown 格式、图片与文档上传、贴纸、消息分片（4000 字符限制）、用户白名单及 Gateway 之外的 cron 消息投递。Python 实现，MIT 许可；README 说明 MAX 平台创建机器人仅限俄罗斯法人、个体经营者与自雇人士。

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

- webhook 与 Long Polling 双通道接入 MAX Bot API
- 命令菜单（/start、/help、/about）在插件内直接处理，不调用 Hermes
- 内联键盘、Markdown、图片/文档上传、贴纸等消息能力
- cron 通知可在 Gateway 未运行时经 standalone_sender 投递到 MAX

## 适用场景

- 让 Hermes Agent 通过 MAX Messenger 与用户对话
- 为组织构建带命令菜单与按钮的 MAX 机器人
- 通过 cron 向 MAX 聊天定时推送通知摘要

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11:  Нативный платформенный плагин для Hermes Agent
> L12:  Подключает мессенджер MAX через Bot API — полная интеграция с AI-агентом
> L207: 4. Остальные сообщения передаются в Hermes Agent

## 星数曲线

```mermaid
xychart-beta
    title "RuslanStrogov/max-hermes-plugin 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8e427408c677` · [字段定义](../../DATASET.md)*
