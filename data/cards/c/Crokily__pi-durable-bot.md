# Crokily/pi-durable-bot

⭐ 502 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Crokily/pi-durable-bot) · [官网](https://pots.sh) · 个人维护 · 中文 README

**开源个人 agent，接入你已有的聊天软件与订阅运行**

运行在用户自己机器上的个人 AI agent（Pots），通过 Slack、Discord、Telegram、飞书、微信、邮件等渠道收发消息，并用已有订阅登录、API key 或本地模型驱动。机制上以 code mode 为核心：agent 获得少量通用工具后自写脚本完成任务，支持崩溃续跑、跨渠道共享记忆、后台子 agent 分工、judge 分类器决定是否回应，以及需要人工步骤时向用户手机发送一次性链接。MIT 许可，Node 24+，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Slack、Discord、Telegram、飞书/Lark、微信、邮件等渠道，一个 bot 多渠道共享记忆
- code mode：agent 自写 JavaScript 脚本调用工具与 MCP 工具并在沙箱执行
- 订阅登录、40+ 提供商 API key、OpenAI 兼容端点或本地模型（Ollama/LM Studio/llama.cpp）皆可驱动
- 崩溃续跑、定时唤醒、后台子 agent，judge 分类器过滤群聊消息

## 适用场景

- 在手机聊天软件里给 agent 派活，让它自主完成并只在需要时通知我
- 让 bot 监控群聊，只在与职责相关时出面处理
- 在本地机器上运行 agent，数据不出本机

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The full personal agent, right inside the chat apps you already use,
> L130: This is **code mode**: the agent gets a few general tools (`read`, `write`, `edit`, `bash`, `grep`, `find`, `scree

## 星数曲线

```mermaid
xychart-beta
    title "Crokily/pi-durable-bot 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 111 --> 537
    line [146, 315, 330, 337, 340, 372, 408, 417, 424, 430, 455, 459, 461, 469, 472, 476, 480, 483, 487, 488, 489, 490, 491, 498, 502, 502]
```

2026-12-03 146 → 2027-01-02 502（+356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d5c89ba1b8dc` · [字段定义](../../DATASET.md)*
