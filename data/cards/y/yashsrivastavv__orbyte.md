# yashsrivastavv/orbyte

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/yashsrivastavv/orbyte) · [官网](https://getorbyte.dev) · 个人维护

**本地编排 Claude Code/Codex 多智能体，把 Jira 工单走到已测 PR**

Orbyte 是运行在本机的编码智能体编排工具：Core 智能体将 Jira 工单或一句话需求拆分为 Dev、QA、Review 任务，每个智能体（Forge/Anvil/Sentry/Lens）在独立的 git worktree 与分支上工作。用户逐步审批：先批准计划、再签收 Dev 产出，CI 失败、评审意见与合并冲突自动回传给写代码的智能体。提供 macOS/Linux 应用、浏览器看板与手机端审批，不自动合并 PR。依赖 git、tmux 与已登录的 Claude Code，开 PR 需 gh 或 glab。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core 计划→用户批准→Dev→签收→QA/Review→PR 的分步流水线
- 每个智能体独立 git worktree 与分支，状态在任务看板展示
- CI 日志、评审意见与合并冲突自动路由回对应 Dev 智能体
- 仅监听 127.0.0.1，无账号、无自有服务器、无分析统计

## 适用场景

- 把 Jira 工单自动拆解为开发、测试、评审并生成 PR
- 在手机上审批智能体的权限请求与签收节点
- 多个编码智能体并行处理工单而互不干扰分支

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A local crew of Claude Code and Codex agents (Dev, QA, Review) that takes a Jira ticket
> L61: |Coding agents|Claude Code; Codex CLI, and Antigravity, Gemini CLI, OpenCode, Copilot CLI and Grok Build for Dev, Q

## 星数曲线

```mermaid
xychart-beta
    title "yashsrivastavv/orbyte 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `061ef1efd4e4` · [字段定义](../../DATASET.md)*
