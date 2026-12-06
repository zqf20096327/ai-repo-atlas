# jeffreycayao/Dev-Labs

⭐ 90 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/jeffreycayao/Dev-Labs) · [官网](http://devlabs.atmt.dev/) · 个人维护

**把终端编码 CLI 编排成多 agent 团队的本地桌面应用**

本地优先的 Electron 桌面应用，把用户已订阅的终端编码 CLI（Claude Code、Codex、Gemini CLI、Grok 等 12 种及自定义命令）包装为独立进程 agent，通过名为 Ramon 的编排器分配任务；agent 经共享 git 仓库（hive）的 outbox/inbox 邮箱协作，各有 Markdown 长期记忆与 3D 办公室头像。提供 268 个预置 persona、技能仓库、MCP 连接器、审批门控与熔断器。依赖用户自有的 AI 账户订阅，不自带模型服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 12 种终端编码 CLI 及自定义命令包装为可编排的多 agent 团队
- hive 机制：本地 git 仓库邮件箱协作 + 单一提交者避免锁冲突
- Ramon 编排器统一接单、派发与升级审批，支持语音指令
- 审批门控、token 预算与熔断器等自主性控制

## 适用场景

- 用已付费的 AI 编码订阅组织多个 agent 并行完成开发任务
- 给非开发者提供自然语言下单、产出网页/文档等交付物的工作台
- 管理电商店铺运营类 agent 团队（接 Pancake POS 等连接器）

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Free, open source and local-first.** A multi-agent harness that works with the AI
> L84: DevLabs is a desktop app that wraps **real terminal-agent CLIs** as fully capable agents,
> L12: Wraps Claude Code, OpenAI Codex, Antigravity and Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "jeffreycayao/Dev-Labs 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 98
    line [7, 8, 60, 63, 64, 67, 68, 69, 76, 80, 82, 84, 87, 88, 89, 90, 90]
```

2026-11-01 7 → 2026-12-06 90（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `27b0df2f0f02` · [字段定义](../../DATASET.md)*
