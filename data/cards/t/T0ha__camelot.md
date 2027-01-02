# T0ha/camelot

⭐ 32 · Elixir · GPL-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/T0ha/camelot) · [官网](https://camelotai.tech) · 个人维护

**自托管后台运行 coding agent 的调度平台**

开源 agent harness：在独立容器中于 GitHub issue 上运行 Claude Code、Codex、Kimi Code、Antigravity 与 OpenCode 等 agent CLI。任务经 6 阶段看板流转，按订阅限额调度，agent 先出计划待人工批准再写代码，PR 须人工审核后合并；支持多 agent 并行、按优先级分发任务、WebSocket 实时会话流、工具白名单与按项目提示词模板。技术栈为 Elixir/Phoenix/Ash/PostgreSQL，需安装至少一个 agent CLI，提供云 beta 与自托管两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent CLI 在独立容器中运行，按订阅限额调度
- 6 阶段看板工作流与计划批准、PR 审核的人工介入机制
- GitHub Issues 同步为任务，PR 合并后任务自动完成
- 自托管：代码不出本地基础设施，PostgreSQL 本地存储

## 适用场景

- 把 GitHub issue 交给后台 agent 处理并生成 PR
- 在多个项目中并行调度多个 coding agent CLI
- 自托管环境里集中管理 agent 任务与会话日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: 🏰 Camelot AI is an open-source agent harness that runs Claude Code, Codex, Kimi Code,
> L42: - **Multi-agent coordination** — Run Claude Code, Kimi Code, Codex, Antigravity and OpenCode agents in parallel acr
> L48: - **Self-hosted** — Your code never leaves your infrastructure. PostgreSQL on your servers. No SaaS dependency.

## 星数曲线

```mermaid
xychart-beta
    title "T0ha/camelot 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 31, 32, 32]
```

2026-12-03 26 → 2027-01-02 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `55f3d916923b` · [字段定义](../../DATASET.md)*
