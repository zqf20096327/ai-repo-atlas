# kunwarVivek/mcp-github-project-manager

⭐ 107 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kunwarVivek/mcp-github-project-manager) · [官网](https://github.com/kunwarVivek/mcp-github-project-manager#readme) · 个人维护

**给 AI coding agents 提供 GitHub Projects 工作队列的 MCP server**

一个 MCP server，将 GitHub Projects v2 转为 agent 项目管理层：agents 注册、认领任务、心跳、提交工作产品待审、按 token 预算消费。提供 21 个复合工具（action 路由到 175 个操作），覆盖 Projects v2、Issues、PR、里程碑、Sprint、分支保护、Releases、GitHub Actions 等 GitHub 原生操作，状态全部存于 GitHub（issue 字段、专用分支文件、评论），无外部数据库。AI 生成/分析/规划工具需 provider key，其余功能无 key 可用。面向使用 Claude Code、Codex、Cursor 等 MCP 客户端的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个复合工具经 action 路由覆盖 175 个操作，附 6 个只读 Resources 与 6 个 Prompt 模板
- agent 注册/任务认领/心跳/工作产品评审的编排循环，支持优先级、技能匹配等多种认领策略
- 按 agent 的 token 预算强制执行（警告阈值与硬停）
- 状态全部存于 GitHub 原生存储，无外部基础设施

## 适用场景

- 让多个 coding agent 通过任务队列分工协作而不冲突
- 把想法经 PRD→任务→GitHub issues 的流水线物化为 issue
- 用 agent 预算与用量记账控制 agent 运行开销

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The task substrate for AI coding agents.** An MCP server that turns GitHub Projects v2 into an agentic project-man
> L120: The AI tools are optional. Without a provider key, everything else works unchanged.
> L118: **Deterministic GitHub surface** — projects, issues, pull requests, milestones, sprints, labels, branches, release

## 星数曲线

```mermaid
xychart-beta
    title "kunwarVivek/mcp-github-project-manager 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 103 --> 108
    line [104, 105, 106, 107, 107]
```

2026-11-07 104 → 2026-12-07 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `71f82163412f` · [字段定义](../../DATASET.md)*
