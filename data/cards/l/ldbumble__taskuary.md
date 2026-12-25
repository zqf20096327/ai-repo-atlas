# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**本地运行的 AI 任务收件箱：邮件聊天工单归一并由人审批**

Taskuary 将邮件、聊天与工单汇入统一任务列表，按来源、发件人、会话上下文与用户规则排序分流；AI agent 可调查请求、收集文件、起草回复（含 GitHub issue 修复、LinkedIn 草稿），所有外发消息需用户审批。提供引导式演示（虚构数据、模拟 agent 会话、无需 AI key）、Game view 虚拟办公视图。收件箱与报告支持 Windows/macOS/Linux，运行 agent 需 Windows 或 macOS，当前版本 v0.5.0.86，1.0 前可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单按来源与规则合并排序为统一任务列表
- agent 执行结果全部经用户审批后才外发（human-in-the-loop）
- 引导式演示使用虚构数据与模拟 agent 会话，无需账号或 AI key
- 未知发件人或含可疑指令的消息会等待用户审查再启动 agent

## 适用场景

- 把供应商邮件自动整理成任务并让 agent 起草议价回复
- 用编码 agent 复现并修复 GitHub issue 后再决定是否开 PR
- 审计场景下多封邮件合并为一个任务并追查账目差异

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L20: The demo uses fictional data and simulated agent sessions. You don’t need an account or an AI key.
> L51: |An agent can handle the request|Choose **Send to agent** or let eligible tasks start automatically. You can set th

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-25"]
    y-axis "stars" 153 --> 160
    line [154, 155, 156, 157, 159, 159]
```

2026-11-26 154 → 2026-12-25 159（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `84998fcbaa3b` · [字段定义](../../DATASET.md)*
