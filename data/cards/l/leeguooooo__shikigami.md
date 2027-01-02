# leeguooooo/shikigami

⭐ 37 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leeguooooo/shikigami) · [官网](https://shikigami.leeguoo.com) · 个人维护 · 中文 README

**AI 代答秘书：以本人账号托管六个聊天平台的自动回复**

在本地电脑上运行的开源个人秘书，读取 Lark/飞书、微信、钉钉、Slack、Telegram、WhatsApp 中的消息，调用用户已登录的 Claude Code 或 Codex 会话判断是否回复并起草内容，再从用户本人账号发出；无需 API key，用量计入用户自有套餐。机制上支持草稿先行（试用态不发送）、用户上线即让位静默、拿不准的消息暂停等待决定、Claude Code/Codex 会话随群聊消息唤醒续跑、邮件待办同步 Apple Reminders。限制：电脑关机不代答；微信存在账号被处罚风险；四个平台处于试用阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以本人账号代答，无机器人入群，草稿跟随个人聊天风格
- 复用已登录的 Claude Code/Codex，无需 API key
- 用户上线自动让位、拿不准即暂停等待人工决定
- 配套 iPhone 应用远程开关与审批，另有邮件待办与日报

## 适用场景

- 开会或睡眠时段让 AI 以本人账号值守客户消息
- 释放类等需要审批的事项集中到一份待决清单
- 把邮件中的待办事项自动整理进 Apple Reminders
- 日常值班期间让会话在群里自动跟进上下文

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open source AI secretary that answers your chats from your own account while you are away.
> L32: Shikigami runs on your own computer and writes with the **Claude Code** or **Codex** you already have. While you ar
> L111:  A message goes from your own chat account to Shikigami on your computer. Your Claude Code or Codex says whether t

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/shikigami 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 38
    line [23, 25, 37, 37]
```

2026-12-30 23 → 2027-01-02 37（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `70e7412e9381` · [字段定义](../../DATASET.md)*
