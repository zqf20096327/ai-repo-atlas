# existential-birds/amelia

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/existential-birds/amelia) · [官网](https://existentialbirds.com/projects/amelia) · 个人维护

**多 Agent 软件开发编排器：人审批门+全链路可观测**

Amelia 是面向软件开发的多 Agent 编排 CLI 工具：任务在 LangGraph 状态机上按 Architect → Developer → Reviewer 流转，在人控制的审批门暂停等待批准。支持三种驱动后端（OpenRouter API、Claude CLI、Codex CLI），可通过 GitHub/Jira issue 触发工作流，配置存于 PostgreSQL 并跨项目共享，仪表盘运行在 localhost:8420。README 声明该仓库已不再积极维护，建议迁移到 Hermes Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Architect → Developer → Reviewer 的 LangGraph 多 Agent 状态机工作流
- 人审批门（approve/reject）与端到端可观测性
- 支持 OpenRouter API、Claude CLI、Codex CLI 三种驱动
- GitHub/Jira issue 集成与队列化工作流

## 适用场景

- 让多 Agent 流水线按 issue 自动生成计划并实现代码
- 在计划批准环节保留人工把关
- 对未提交的改动做本地代码审查

## 场景标签

`Agent 框架` `多智能体` `代码审查` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: Amelia is multi-agent orchestration for software development with human-in-the-loop approval gates and end-to-end o
> L90: Amelia runs your task through specialized agents (Architect → Developer → Reviewer) on a LangGraph state machine, p

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/amelia 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b1fc8abb2ec7` · [字段定义](../../DATASET.md)*
