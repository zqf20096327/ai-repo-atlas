# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件/聊天/工单合并为任务列表并由 AI 代理处理的桌面应用**

Taskuary 将邮件、聊天与工单汇入统一任务列表：按来源、发件人与用户规则路由消息，代理可收集文件、做分析并起草回复，所有外发需用户审批。支持按仓库配置 GitHub issues 的代理自动启动、代理延时跟进与任务重开。本地运行，提供 Windows 安装包与 PyPI 安装；可选 Claude Code、Codex、Gemini、API 提供商或本地模型作为代理，Linux 仅支持收件箱与报告。当前为 v0.5.0.56 早期版本，1.0 前可能有破坏性变更。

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

- 邮件/聊天/工单合并为统一任务列表，规则驱动路由
- 人工审批后方可外发（human-in-the-loop）
- 代理可自动启动、延时跟进并携带上下文恢复任务
- 本地运行，支持本地模型或多家代理后端

## 适用场景

- 让代理预处理供应商邮件并起草回复，人工审批后发送
- 按仓库让编码代理修复 GitHub issue 并复现测试
- 跨邮件、Teams、WhatsApp 的多渠道任务跟进

## 场景标签

`工作流自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary turns email, chats and tickets into one task list.** AI agents can research a request, gather files and 
> L79: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-23"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159, 159]
```

2026-11-24 152 → 2026-12-23 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `78e1881c52ae` · [字段定义](../../DATASET.md)*
