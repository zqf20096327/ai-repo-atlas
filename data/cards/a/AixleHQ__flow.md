# AixleHQ/flow

⭐ 51 · Ruby · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/AixleHQ/flow) · [官网](https://flow.aixle.com) · 组织维护

**团队级编码 Agent 控制台：看板卡片触发容器化工作流**

基于 Rails 与 React 的自托管平台，把 AI 编码 Agent 纳入团队协作流程：在 Kanban 看板拖动卡片即可触发绑定的工作流，DAG 引擎按步骤（如 Plan、Implement、Run tests、Open PR）在独立 Docker 容器中运行 Claude Code、Cursor CLI、Codex 等 Agent，带重试、审批门与并行步骤；底层用 Temporal 保障长任务持久执行，按会话统计 token 与费用，通过 MCP 集成工具。需自行组装生产部署（PostgreSQL、Redis、Temporal、S3 存储）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 看板列→工作流绑定，拖卡触发 Agent 运行
- DAG 工作流引擎：重试、审批门、并行步骤
- 9 种编码 Agent CLI 各自容器隔离运行（本地 Docker/生产 Kubernetes）
- 按会话追踪 token 与费用，MCP 原生工具集成

## 适用场景

- 团队统一看板上派发任务给编码 Agent
- 审计每个 Agent 会话的执行轨迹与成本
- 用审批门和重试管理长时间自动编码流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: Aixle Flow is the layer above the agent — the Kanban board, the workflow
> L36: - A **DAG workflow engine** with retries, approval gates, and parallel steps
> L37: - **Container-isolated** agent execution (Claude Code, Cursor CLI, Codex, Gemini CLI, Antigravity CLI, Grok CLI, Ki

## 星数曲线

```mermaid
xychart-beta
    title "AixleHQ/flow 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 44 --> 52
    line [45, 48, 49, 50, 51, 51]
```

2026-12-09 45 → 2026-12-19 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2fde2200f6b` · [字段定义](../../DATASET.md)*
