# clayrune-io/clayrune

⭐ 23 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/clayrune-io/clayrune) · [官网](https://clayrune.io) · 个人维护

**本地运行的多 Claude Code agent 任务管理仪表盘**

Clayrune 是在已有 Claude Code 会话之上运行的管理面板：把多个项目的 agent 会话汇总到一个仪表盘，支持定时/间隔/cron 调度无人值守运行、跨会话长期记忆与项目台账、git worktree 隔离并行 agent、token/成本统计与 GitHub Issues 双向同步。通过移动 App 经安全隧道远程访问。架构为 Flask 后端 + 无构建步骤的前端 + JSON 文件存储，以子进程方式调用 claude CLI。源码运行需 Python 3.9+ 和 Claude CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多项目单仪表盘汇总所有 Claude Code agent 会话
- 调度器（once/daily/interval/cron）支持无人值守运行，等待用户时发出信号
- 跨会话长期记忆与每项目记忆 agent
- 同时支持 Claude Code 之外的 Gemini、Codex、Aider、OpenCode、Goose

## 适用场景

- 同时管理多个项目里的多个编码 agent
- 让 agent 定时自主检查逾期任务并跟进
- 通过手机远程查看和介入 agent 运行
- 多 agent 并行时用 worktree 隔离避免覆盖

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Clayrune is a dashboard over the Claude Code sessions you already run. Every
> L217: instead of a database, and the `claude` CLI spawned as a subprocess. One Python

## 星数曲线

```mermaid
xychart-beta
    title "clayrune-io/clayrune 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 17 --> 24
    line [18, 22, 23, 23]
```

2026-11-23 18 → 2026-12-22 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cd1ceb522caf` · [字段定义](../../DATASET.md)*
