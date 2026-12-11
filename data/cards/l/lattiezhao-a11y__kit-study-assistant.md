# lattiezhao-a11y/kit-study-assistant

⭐ 4 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/lattiezhao-a11y/kit-study-assistant) · 个人维护 · 中文 README

**KIT 学生自托管 Telegram 学习助手：汇总邮件、ILIAS 截止与提醒**

面向 KIT 学生的自托管 Telegram 机器人：通过只读 IMAP 读取多个邮箱、抓取 ILIAS 课程与论坛，生成定时邮件摘要、截止日期提醒与论坛一句话总结，并支持自然语言对话管理待办与课表。仅用 Python 标准库，零依赖，靠 diff 比较只把新增内容发给 LLM 以控制 token 消耗。设计为只读、不发送不删除邮件；ILIAS 登录目前仅支持 KIT，邮箱部分兼容任意 IMAP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时邮件摘要按 must act / maybe read / ignored 分类，邮件只读不标记已读
- 聚合 ILIAS 日历、课程页、文件夹名与练习 PDF 的截止日期
- 聊天机器人约 500 行，21 个工具，仅 1 次 LLM 批量调用/任务
- 仅 Python 标准库零依赖，可在树莓派或小服务器运行

## 适用场景

- 把大学邮箱、Gmail 和 ILIAS 截止日期收进一个 Telegram 对话
- 按时收到作业与注册截止的紧急提醒
- 每天一条摘要了解 ILIAS 论坛新回复
- 用中文或德语自然语言查询和添加待办

## 场景标签

`聊天机器人` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A self-hosted Telegram bot, powered by an LLM, that reads your inboxes, your ILIAS courses and their forums, and kee
> L89: - **Every source has its own small script** that runs on a timer (systemd on the Pi, `scheduler.py` in Docker). The
> L128: You also need a Telegram bot token from @BotFather and an API key for any OpenAI-compatible LLM (I use DeepSeek).

## 星数曲线

```mermaid
xychart-beta
    title "lattiezhao-a11y/kit-study-assistant 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `907db6476af8` · [字段定义](../../DATASET.md)*
