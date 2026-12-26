# ldbumble/taskuary

⭐ 160 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**本地运行的 AI 工作台：邮件聊天工单合并任务列表，代理草稿需人工批准**

Taskuary 将邮件、聊天和工单汇入一个任务列表，按来源、发件人、会话上下文和用户规则路由；AI 代理可调查请求、收集文件并起草回复（邮件、WhatsApp、LinkedIn、GitHub issue 等），所有外发内容保持草稿直到用户批准发送，未知发件人或含可疑指令的消息会等待人工审核。提供交互式演示（无需账号或 AI key），支持 Game view 可视化视图。收件箱与报表可在 Windows/macOS/Linux 运行，代理功能要求 Windows 或 macOS。当前版本 v0.5.1.1，1.0 前可能存在破坏性变更。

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

- 多来源消息合并为任务列表并自动路由（合并跟进/FYI/待人工）
- 代理草稿外发前须经用户批准，可保存权限或设置每日 AI 调用上限
- 支持选择 Claude Code、Codex、Gemini、API provider 或本地模型作为代理
- 代理可定时回访任务并起草跟进回复

## 适用场景

- 将供应商邮件整理成成本分析并起草议价回复
- 合并多封审计邮件为一个任务并追踪账目差异
- 让编码代理复现 bug、修复并跑测试后再决定是否开 PR

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary brings email, chats and tickets into one task list.** AI agents can investigate requests, gather files a
> L101: 1. Choose **Claude Code**, **Codex**, **Gemini**, an API provider or a local model. Your provider may charge for u

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-26"]
    y-axis "stars" 154 --> 160
    line [155, 156, 157, 159, 159]
```

2026-11-27 155 → 2026-12-26 159（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4df3fcc095cd` · [字段定义](../../DATASET.md)*
