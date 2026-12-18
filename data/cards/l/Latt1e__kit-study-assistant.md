# Latt1e/kit-study-assistant

⭐ 4 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Latt1e/kit-study-assistant) · 个人维护 · 中文 README

**KIT 学生的自托管 Telegram 学习助手：聚合邮件与 ILIAS 截止日期**

面向 KIT 学生的自托管 Telegram 机器人：定时读取多个邮箱（只读 IMAP）与 ILIAS 课程页面、论坛，生成每日邮件摘要、论坛一句话摘要、早晨日程汇总，并将截止日期拆分为义务与机会两类提醒；聊天侧为约 500 行的工具调用 agent，提供 21 个工具，最多 6 轮调用，设置修改需用户确认。仅用 Python 标准库实现，按变化内容裁剪后送入 LLM 以控制 token 消耗，支持中文与德语界面。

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

- 读取邮箱与 ILIAS 课程/论坛，生成分类摘要与统一截止日期清单
- 21 个工具的 Telegram 聊天 agent，设置变更需用户回复确认
- 仅变更内容送入 LLM，无变化时 0 token，零第三方 Python 依赖
- 邮箱全程只读（BODY.PEEK、无 SMTP 代码），论坛内容匿名化后送模型

## 适用场景

- 把分散在多个邮箱和 ILIAS 里的截止日期汇总到一个 Telegram 对话
- 每天定时收到按重要性分类的邮件摘要与紧急事项提醒
- 用中文或德语自然语言查询日程、添加待办、管理课程跟踪

## 场景标签

`聊天机器人` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A self-hosted Telegram bot, powered by an LLM, that reads your inboxes, your ILIAS courses and their forums, and kee
> L82: It's a pipeline plus a tool-calling agent, and you talk to it through Telegram.
> L130: You also need a Telegram bot token from @BotFather and an API key for any OpenAI-compatible LLM (I use DeepSeek).

## 星数曲线

```mermaid
xychart-beta
    title "Latt1e/kit-study-assistant 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-18 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a8283db63611` · [字段定义](../../DATASET.md)*
