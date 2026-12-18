# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 个人维护 · 中文 README

**将邮件/聊天/工单合为一个任务列表、由 agent 处理且经人工批准的本地工作台**

开源的本地优先工作台：把邮件、聊天与工单聚合为统一任务列表，按来源、发件人与规则路由消息——可并入既有任务、自动启动 agent、留给人处理或归入 FYI。agent 可执行调查、生成草稿、修复代码并运行测试，发送回复与关闭任务由用户分别批准；未知发件人或疑似操纵 AI 的消息会暂停自动处理。Windows 提供安装包，其余平台以 Python 3.10+ 运行；可选 Claude Code、Codex、Gemini、API provider 或本地模型，Linux 仅支持收件箱与报告。当前为 v0.5.0.25 早期版本，1.0 前可能有破坏性变更。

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

- 邮件、聊天、工单聚合为统一任务列表并按规则路由
- 人工批准后才发送：回复与关闭是分开的决策
- agent 可跨回合等待并延续同一任务上下文
- 支持 Claude Code/Codex/Gemini、API provider 或本地模型

## 适用场景

- 将多渠道工作消息自动整理并委派 agent 起草回复
- 让 agent 自动处理 GitHub issue 并在开启 PR 前人工审批
- 本地运行、无需 AI key 的演示与试用

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: Taskuary brings email, chats and tickets into one work list. It groups related messages, sets aside routine updates
> L79: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup
> L31: |An agent can do the work|General and coding agents have separate auto-start settings. Eligible work can begin whil

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-18"]
    y-axis "stars" 151 --> 158
    line [152, 154, 155, 156, 157, 157]
```

2026-11-19 152 → 2026-12-18 157（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a5825d199f5` · [字段定义](../../DATASET.md)*
