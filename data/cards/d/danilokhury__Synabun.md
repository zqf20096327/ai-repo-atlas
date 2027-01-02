# danilokhury/Synabun

⭐ 77 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/danilokhury/Synabun) · [官网](https://synabun.ai) · 个人维护

**本地优先的编码 agent 编排层：持久记忆加多 agent 调度**

面向 Claude Code、Codex CLI、OpenCode、Antigravity 的开源 agent harness（ADE）：一个 Assistant 负责规划并将任务路由给受监督的 worker，多 agent 团队在隔离的 git worktree 中并行工作，测试通过后才合入。内置基于 MCP 的持久记忆服务端（本地 SQLite 与本地嵌入 Transformers.js all-MiniLM-L6-v2），提供浏览器与 computer use、循环与定时任务、技能库与风格指南、3D 记忆地图。本地运行、无云账户、无 Docker；各 provider 保留各自的登录与计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 持久记忆服务端：本地 SQLite + 本地嵌入，任何 MCP 客户端可接入
- Assistant 分类任务并生成路由卡，按 provider 目录提议模型
- 多 agent 团队在隔离 git worktree 工作，测试通过后合入
- 提供浏览器持久配置、computer use、循环调度与技能库

## 适用场景

- 将多个编码 CLI agent 纳入统一界面并行调度
- 让 agent 跨会话记住项目决策并从上次进度继续
- 把一个任务按文件拆分给多个 worker 并行开发
- 为 Cursor、Windsurf 等 MCP 客户端提供记忆与工具

## 场景标签

`Agent 记忆` `多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L30: SynaBun is an **agent harness**: the layer that sits around your coding agents so they can do real work together, s
> L45: |**What it is**|An agent harness (Agent Development Environment) for AI coding agents, with a built-in MCP memory s
> L51: |**Storage and embeddings**|Local SQLite with local embeddings (Transformers.js `all-MiniLM-L6-v2`)|

## 星数曲线

```mermaid
xychart-beta
    title "danilokhury/Synabun 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-22", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 75 --> 79
    line [76, 77, 78, 77, 78, 77, 77]
```

2026-12-04 76 → 2027-01-02 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3b7efa7e87db` · [字段定义](../../DATASET.md)*
