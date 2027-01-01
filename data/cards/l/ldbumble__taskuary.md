# ldbumble/taskuary

⭐ 162 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**把邮件/聊天/工单整合为任务清单并交 AI agent 处理的本地应用**

开源工作台，将邮件、聊天消息和工单汇总为一个按规则排序的任务清单；AI agent 可调查请求、收集文件并起草回复，所有回复保持草稿状态，需用户审核后才能发送。工作区支持选择 Claude Code、Codex、Gemini、API 提供商或本地模型；可配置自动启动 agent、每日 AI 调用上限与保存权限。收件箱与报告支持 Windows/macOS/Linux，运行 agent 需 Windows 或 macOS；提供 Windows 安装包与 PyPI 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单合并为统一任务清单，含规则路由与 FYI 分流
- agent 起草回复，发送前需用户审核（human-in-the-loop）
- 支持 Claude Code、Codex、Gemini、API 提供商或本地模型作为后端
- 本地运行，含演示模式（无需账号或 AI key）

## 适用场景

- 把供应商邮件整理成任务并由 agent 起草报价回复
- 审计类多封邮件合并为一个任务并自动收集文件
- 连接 GitHub 仓库让编码 agent 复现并修复问题后审核

## 场景标签

`工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L51: |An agent can handle the request|On work from people you know, an agent can start by itself. You can turn that off,
> L101: 1. Choose **Claude Code**, **Codex**, **Gemini**, an API provider or a local model. Your provider may charge for u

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0f5663f7359c` · [字段定义](../../DATASET.md)*
