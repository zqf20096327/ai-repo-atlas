# zhouyg1992/nectar

⭐ 16 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zhouyg1992/nectar) · 个人维护 · 中文 README

**把聊天消息路由给本地 coding agent 的多引擎调度网关**

以 Go 编写的路由层：将 Feishu/Lark、DingTalk、Telegram 的聊天消息转发给本机已安装的 coding agent（Codex、Claude Code、Cursor Agent、OpenCode、Pi、Antigravity），并把进度与结果流回聊天。通过每会话独立 git worktree 实现并行不冲突；失败运行产生待审批的记忆候选，审批后注入；支持会话持久化、cron/定时/一次性任务、图片与文件收发。支持配置访问白名单，后台服务方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话独立 git worktree，同工作区内串行、跨聊天并发的隔离机制
- 可审批的记忆：失败运行生成 pending 候选，经 dashboard 批准后才注入
- 运行中任务可注入上下文（/steer、/append、/ps、/btw）
- 支持 6 个引擎与 3 个聊天平台，含定时任务与文件双向传输

## 适用场景

- 在飞书/钉钉群里远程驱动本机的 Codex 或 Claude Code 干活
- 多个 agent 在同一仓库并行工作而不互相覆盖
- 用 cron 让 agent 定时执行维护任务

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Nectar routes chat messages to coding agents on your machine and streams progress and results back. It does more th
> L17:  Feishu, DingTalk, and Telegram messages flow through Nectar to Codex, OpenCode, Cursor Agent, Claude Code, or Pi
> L126: |Engine|Status|Invocation|

## 星数曲线

```mermaid
xychart-beta
    title "zhouyg1992/nectar 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-28 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3bfdb22da551` · [字段定义](../../DATASET.md)*
