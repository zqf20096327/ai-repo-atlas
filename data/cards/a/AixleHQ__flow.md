# AixleHQ/flow

⭐ 51 · Ruby · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/AixleHQ/flow) · [官网](https://flow.aixle.com) · 组织维护

**团队级 AI 编码 agent 编排控制台：看板触发容器化工作流**

基于 Rails 8 + React 19 的平台，将看板卡片绑定到 DAG 工作流，触发 Claude Code、Cursor CLI、Codex 等编码 agent 在独立容器（本地 Docker、生产 Kubernetes）中执行 Plan、Implement、跑测试、开 PR 等步骤；底层用 Temporal 支持长时运行、重试与审批门，按会话记录 token 与费用。面向需要统一管理、审计和成本追踪多个 agent 任务的团队。安装通过 git clone 后 make setup 构建容器完成。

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

- 看板列→工作流绑定，拖卡触发 agent 运行
- DAG 工作流引擎，支持重试、审批门与并行步骤
- 容器隔离执行 7 种 CLI agent，MCP 协议集成工具
- 按会话统计 token 与成本

## 适用场景

- 团队协作时统一查看 agent 运行状态、执行记录与成本
- 通过看板卡片把编码任务分派给 agent 自动完成
- 对多步骤编码工作流设置审批门与失败重试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: Aixle Flow is the layer above the agent — the Kanban board, the workflow
> L37: - **Container-isolated** agent execution (Claude Code, Cursor CLI, Codex, Gemini CLI, Antigravity CLI, Grok CLI, Ki
> L40: - **Temporal** under the hood for durable, long-running runs

## 星数曲线

```mermaid
xychart-beta
    title "AixleHQ/flow 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 44 --> 52
    line [45, 48, 49, 50, 51, 51]
```

2026-12-09 45 → 2026-12-18 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `68a01c3e70fd` · [字段定义](../../DATASET.md)*
