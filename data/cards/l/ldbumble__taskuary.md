# ldbumble/taskuary

⭐ 155 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**本地运行的 AI 收件箱工作台：代理代办，用户审批后发出**

Taskuary 把邮件（Gmail/Outlook）、聊天（Slack/Teams/WhatsApp/Telegram）、GitHub、告警与定时报告汇入单一任务列表，按需处理/可等待/仅知会排序；代理读取线程、使用系统与真实浏览器完成草稿、表格、表单等，产出以卡片等待用户按下 Send/Pay/Post。数据存于本地单文件，可选本地模型使数据不出本机。针对提示注入采取分级限制：分诊无工具、陌生发件人需 Trust 确认、凭证不进入托管模型提示。提供 Windows 安装包、pip、Docker 与浏览器演示。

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

- 邮件/聊天/工单/报告汇入统一任务列表并自动排序
- 代理产出以卡片等待用户审批，未按下按钮不发出
- 提示注入缓解：分诊无工具、陌生发件人触发 Trust 确认、DMARC/DKIM 校验
- 本地单文件存储，支持本地模型；学习用户写作风格生成 LEARNED.md

## 适用场景

- 把多渠道消息整理成一个待办列表逐一处理
- 让代理起草回复/表格/发帖后由我审批发送
- 在本地运行 AI 助手处理收件箱且数据不出机

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L13: Taskuary pulls mail, chats, tickets and reports into one list. An agent works each item - researches, drafts the
> L17: Runs on your computer. Free, open source, bring your own AI (Claude Code, Codex, Gemini, an API key, or a local

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 140 --> 156
    line [143, 144, 143, 141, 148, 149, 150, 151, 152, 154, 155, 155]
```

2026-10-28 143 → 2026-11-30 155（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `176d9477a820` · [字段定义](../../DATASET.md)*
