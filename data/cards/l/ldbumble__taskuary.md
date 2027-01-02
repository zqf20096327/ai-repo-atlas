# ldbumble/taskuary

⭐ 162 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件/聊天/工单整合成一个任务列表，经人工审批后由 AI agent 执行的本地工作工具**

Taskuary 将邮件、聊天和工单聚合为单一任务列表，AI agent 可调查请求、收集文件并起草回复，所有发送操作需用户审批。排序机制依据消息来源、发送者、会话上下文与用户规则，支持合并后续消息为同一任务、将资讯类消息归入 FYI。可连接 Gmail/Outlook/Teams 收件箱与 GitHub/GitLab 仓库，支持 Claude Code、Codex、Gemini、API 或本地模型作为 agent 后端。以 pip 安装或 Windows 安装包分发，运行于本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单聚合为任务列表，按来源与规则排序
- 回复保持草稿状态，发送需人工审批（human-in-the-loop）
- 支持 Claude Code、Codex、Gemini、API 提供商或本地模型
- 本地运行（Windows/macOS/Linux），Linux 上 agent 需要 bubblewrap 与 slirp4netns

## 适用场景

- 把供应商邮件转成成本分析和草拟回复，审批后再发送
- 在 GitHub 仓库中让编码 agent 修复问题并决定是否开 PR
- 按规则把资讯类消息归入 FYI，减少任务列表噪音
- 本地运行以处理工作邮件而不外发数据

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L102: 1. Choose **Claude Code**, **Codex**, **Gemini**, an API provider or a local model. Your provider may charge for u
> L107: Replies stay drafts until you press **Send**. Payments, merges and releases wait for your press too. Your AI appro

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 154 --> 163
    line [155, 156, 157, 159, 160, 162, 162]
```

2026-12-03 155 → 2027-01-02 162（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `83826cb5ee62` · [字段定义](../../DATASET.md)*
