# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**本地运行的邮件/聊天/工单任务收件箱，由 AI 代理起草、人来审批**

Taskuary 将邮件、聊天与工单合并为按规则排序的任务列表，AI 代理可调查请求、汇集文件并起草回复，所有外发内容需用户审批后才能发送。路由机制按消息来源、发件人、上下文与用户规则合并跟进消息或归入 FYI；支持 GitHub issue 驱动的编码代理与自动启动权限控制。数据本地运行，MIT 许可，支持 Windows 安装包或 Python 3.10+ 通过 PyPI 安装；代理运行仅限 Windows/macOS，v1.0 前可能有破坏性变更。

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

- 邮件/聊天/工单合并为单一有序任务列表，外发前需人工审批
- 代理可调查请求、汇集文件、起草并跟进回复（如催要缺失的运单号）
- 工作区可选 Claude Code、Codex、Gemini、API 提供商或本地模型
- 提供 18 秒引导演示与虚拟办公室 Game 视图（Agent Floor/Meeting Room/Memory Archive）

## 适用场景

- 把供应商往来邮件交给代理做成本分析并起草回复，我审批后再发送
- 审计场景下将多封邮件合并为一个任务，由代理汇集文件并解释账目差异
- 在 GitHub 仓库中让编码代理复现并修复导入错误，我再决定是否开 PR
- 本地运行、无需云端，处理关注隐私的工作邮件

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L51: |An agent can handle the request|Choose **Send to agent** or let eligible tasks start automatically. You can set th
> L101: 1. Choose **Claude Code**, **Codex**, **Gemini**, an API provider or a local model. Your provider may charge for u

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-24"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159, 159]
```

2026-11-25 152 → 2026-12-24 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8aa37f357f64` · [字段定义](../../DATASET.md)*
