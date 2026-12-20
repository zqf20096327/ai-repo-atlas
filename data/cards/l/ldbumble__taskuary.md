# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**面向个人工作者的本地邮件/聊天/工单 AI 任务代理工具**

将邮件、聊天和工单汇总为一个有序任务列表的桌面应用：AI agent 可调查请求、收集文件并起草回复，所有外发内容需用户审批（human-in-the-loop）。按来源、发件人与用户规则自动分流消息（并入原任务、派给 agent、留给人处理或归入 FYI），支持按仓库/发件人启用自动启动、任务等待与重开。开源，本地运行，内置演示数据无需账号或 AI key。Windows 提供安装包，另可用 Python 安装；Linux 仅支持收件箱与报告。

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

- 邮件/聊天/工单统一为一个任务列表，外发前强制人工审批
- 基于来源、发件人与规则的消息自动分流（含反提示注入的挂起审查）
- agent 可等待特定人物或定时回查，续接原任务上下文
- 支持 Claude Code、Codex、Gemini、API 提供商或本地模型

## 适用场景

- 让 agent 调查邮件中的账务差异并起草回复供审批
- GitHub issue 自动复现 bug、修复并跑测试，由人决定是否开 PR
- 在本地私有环境下处理工作邮件而不外发数据前先审查草稿

## 场景标签

`工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Taskuary turns email, chats and tickets into one task list.** AI agents can research a request, gather files and d
> L72: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-20"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159, 159]
```

2026-11-21 152 → 2026-12-20 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee6c58193066` · [字段定义](../../DATASET.md)*
