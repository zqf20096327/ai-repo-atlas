# ldbumble/taskuary

⭐ 162 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**本地运行的 AI 工作收件箱：邮件聊天工单合并由 agent 起草、人工审批**

Taskuary 将邮件、聊天与工单合并为一个任务列表，AI agent 可调查请求、收集文件并起草回复；所有回复保持草稿状态，直到用户按下发送，付款、合并、发布等操作同样等待人工批准。排序机制按来源、发件人、会话上下文与用户规则分派任务，未知发件人或含可疑指令的消息先等待审查。支持接入 Gmail/Outlook/Teams、GitHub/GitLab 仓库，可选择 Claude Code、Codex、Gemini、API 或本地模型作为 agent 后端，数据在用户电脑上本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单合并为一个按规则排序的任务列表
- 人工审批机制：回复保持草稿，发送前需用户确认
- agent 自动跟进：等待回复或定时回查并起草追补消息
- 本地运行，无需账户即可体验带脚本 agent 会话的 demo

## 适用场景

- 把供应商邮件自动整理为任务并由 agent 起草回复
- 审计邮件合并为一个任务，核对文件后逐条审批发送
- 在 GitHub 仓库让编码 agent 复现修复问题并审查是否开 PR
- 对 LinkedIn 帖子发布前检查账号、受众与措辞

## 场景标签

`工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L100: 1. Choose **Claude Code**, **Codex**, **Gemini**, an API provider or a local model. Your provider may charge for u
> L105: Replies stay drafts until you press **Send**. Payments, merges and releases wait for your press too. Your AI appro

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 154 --> 163
    line [155, 156, 157, 159, 160, 162, 162]
```

2026-12-02 155 → 2027-01-01 162（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d7a8f594eb04` · [字段定义](../../DATASET.md)*
