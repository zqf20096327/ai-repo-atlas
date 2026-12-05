# ldbumble/taskuary

⭐ 156 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件、聊天、工单汇成一列并由 AI 代办的本地桌面工具**

Taskuary 将邮件（Gmail/Outlook）、聊天（Slack/Teams/WhatsApp/Telegram）、GitHub、告警与定时报告汇入同一任务列表，由 agent 读取上下文、查资料、使用真实浏览器完成工作，产出待发送的回复、帖文或付款，用户按键批准后才发出。支持自带 AI（Claude Code、Codex、Gemini、API key 或本地模型），数据保存在本地单文件；针对提示注入设置分级限制：分诊模型无工具、陌生发件人需信任确认、凭证不进入提示。v0.4.7.1，1.0 前可能有破坏性变更。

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

- 邮件、聊天、工单、报告汇入单一任务列表并自动分类
- 每项任务以对话形式呈现 agent 的执行过程与结果
- 人工批准才发送：Send/Pay/Post 等待卡片确认
- 针对提示注入的分步限制与 LEARNED.md 记忆机制

## 适用场景

- 用一个界面处理多个收件箱和工单，由 AI 起草回复
- 让 agent 填表、做表格、发布帖文后人工一键批准
- 通过 WhatsApp/Telegram 在手机上处理任务列表

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11: **AI agents that work your inbox. You approve what leaves.**
> L13: Taskuary pulls mail, chats, tickets and reports into one list. An agent works each item - researches, drafts the
> L91: Taskuary reads text written by strangers, so it assumes some of it is written to steer the AI. No model reliably

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 140 --> 157
    line [143, 141, 148, 149, 150, 151, 152, 154, 155, 156, 156]
```

2026-11-02 143 → 2026-12-05 156（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `97980c2116b8` · [字段定义](../../DATASET.md)*
