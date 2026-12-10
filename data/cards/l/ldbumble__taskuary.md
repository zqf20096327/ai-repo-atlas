# ldbumble/taskuary

⭐ 157 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件/聊天/工单聚成一列、由 agent 处理且需人工批准的本地工作台**

本地运行的开源工作台：将 Gmail/Outlook、Slack/Teams/WhatsApp/Telegram、GitHub、告警与定时报告汇入同一列表并分拣为 Tasks/Reports/FYI；agent 对每条任务读取线索、查询系统、使用真实浏览器，产出回复、带附件的帖子、代填的支付页等成品，每项外发动作以卡片形式等待用户点击 Send/Pay/Post 批准。通过 LEARNED.md 记忆用户偏好；针对提示注入采取分级防护（triage 无工具、陌生人不触发 agent、凭据不进入托管模型提示）。Windows 安装包或 pip/Docker 运行，需 Python 3.10+，自带浏览器 Demo；早期版本 v0.4.8.3，1.0 前可能有破坏性变更。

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

- 邮件/聊天/工单/报告汇入单一列表并自动分拣为 Tasks、Reports、FYI
- agent 产出成品（回复、帖子、填好的支付页），外发全部需人工按钮批准
- 提示注入防护：triage 无工具、陌生发件人需 Trust、凭据从提示中剥离
- 本地文件存储；配本地模型时数据不出本机

## 适用场景

- 把多个收件箱和群聊统一到一个待办列表处理
- 让 agent 起草回复/帖子/表格，人工确认后再发出
- 用本地模型处理邮件以保持数据不出本机
- 通过 WhatsApp 或 Telegram 在手机上处理任务列表

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L13: Taskuary pulls mail, chats, tickets and reports into one list. An agent works each item - researches, drafts the
> L14: reply, builds the spreadsheet, fills the form - and hands you one button: **Send**, **Pay**, **Post**. Nothing goes
> L17: Runs on your computer. Free, open source, bring your own AI (Claude Code, Codex, Gemini, an API key, or a local

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-10"]
    y-axis "stars" 148 --> 158
    line [149, 150, 151, 152, 154, 155, 156, 157, 157]
```

2026-11-11 149 → 2026-12-10 157（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `610cc146ddef` · [字段定义](../../DATASET.md)*
