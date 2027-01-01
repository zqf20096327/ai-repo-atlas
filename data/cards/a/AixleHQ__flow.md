# AixleHQ/flow

⭐ 55 · Ruby · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AixleHQ/flow) · [官网](https://flow.aixle.com) · 组织维护

**团队级看板控制面，编排多个编码 Agent 容器化运行**

基于 Rails 与 React 的自托管平台：看板卡片触发绑定的工作流，按 DAG 步骤（规划、实现、测试、开 PR）在隔离容器中运行编码 Agent（Claude Code、Codex、Cursor CLI 等 8 种），团队共享会话记录、审计日志与按会话的 token/费用统计。内置重试、审批门与并行步骤，底层用 Temporal 保障长时间任务的持久执行。生产部署需自备 PostgreSQL、Redis、Temporal 与 S3 兼容存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 看板列绑定工作流，拖卡即触发 Agent 运行
- DAG 工作流引擎：重试、审批门、并行步骤
- 容器隔离运行 8 种编码 Agent CLI（本地 Docker/生产 Kubernetes）
- 按会话统计 token 与费用，MCP 协议接入工具

## 适用场景

- 团队统一管理多名成员委派给编码 Agent 的任务
- 为 Agent 运行建立共享的审计与成本记录
- 用看板流程自动化从规划到开 PR 的开发环节

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L30: Aixle Flow is the layer above the agent — the Kanban board, the workflow
> L37: - A **DAG workflow engine** with retries, approval gates, and parallel steps
> L38: - **Container-isolated** agent execution (Claude Code, Cursor CLI, Codex, Antigravity CLI, Grok CLI, Kiro CLI, Copi

## 星数曲线

```mermaid
xychart-beta
    title "AixleHQ/flow 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 44 --> 56
    line [45, 48, 49, 50, 51, 52, 54, 55, 55]
```

2026-12-09 45 → 2027-01-01 55（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `63f04f9ff017` · [字段定义](../../DATASET.md)*
