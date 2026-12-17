# ldbumble/taskuary

⭐ 157 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件、聊天、工单合并为一个任务清单并交 AI agent 处理**

本地运行的桌面工作管理工具：将邮件、Teams/Gmail/WhatsApp 等渠道消息按来源、发件人、会话与用户规则路由为任务，可合并相关消息、归档例行更新到 FYI；通用与编码 agent 可自动或手动接手任务，回复发送与关闭任务需用户分开批准，并保留审批与权限撤销机制。支持 Windows 安装包或 pip 安装，内置无需账号与 AI key 的演示数据。当前版本 v0.5.0.15，1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多渠道消息合并为任务并解释路由原因（Came from）
- agent 工作需用户审批后才能对外发送（human-in-the-loop）
- 内置演示数据，无需账号或 AI key 即可体验
- agent 可等待指定人员回复或定时回查任务

## 适用场景

- 把六个渠道的邮件与工单整理成一张待办清单
- 让 agent 先做例行调查，代码改动留给人工交接
- 审批 agent 生成的回复草稿后再对外发送

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: Taskuary brings email, chats and tickets into one work list. It groups related messages, sets aside routine updates
> L27: |An agent can do the work|General and coding agents have separate auto-start settings. Eligible work can begin whil
> L69: pip install taskuary

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-17"]
    y-axis "stars" 150 --> 158
    line [151, 152, 154, 155, 156, 157, 157]
```

2026-11-18 151 → 2026-12-17 157（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3fabb167c3eb` · [字段定义](../../DATASET.md)*
