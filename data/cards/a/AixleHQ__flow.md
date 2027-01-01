# AixleHQ/flow

⭐ 55 · Ruby · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AixleHQ/flow) · [官网](https://flow.aixle.com) · 组织维护

**给开发团队的 AI 编码 agent 编排控制台：看板触发容器化运行**

面向需要多人协作使用 AI 编码 agent 的开发团队，提供看板列绑定工作流、DAG 工作流引擎（重试、审批门、并行步骤）、容器隔离的 agent 会话执行、MCP 工具集成以及按会话统计 token 与成本的机制。底层使用 Temporal 保证长时间运行的可持久化执行；技术栈为 Rails 8 + PostgreSQL + Redis + React 19，本地通过 Docker Compose 与 Makefile 运行，生产部署需自行组装服务（PostgreSQL、Redis、Temporal、S3 兼容存储），Kubernetes 清单不在仓库内。Apache 2.0 许可。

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

- 看板列→工作流绑定：拖卡片即触发 agent 运行
- DAG 工作流引擎支持重试、审批门与并行步骤
- 九种编码 agent CLI 在各自容器中隔离执行（本地 Docker / 生产 Kubernetes）
- 按会话统计 token 与美元成本，附审计日志

## 适用场景

- 团队看板上派卡给 agent，自动完成计划、实现、测试并开 PR
- 统一查看全团队 agent 运行状态、执行轨迹与成本
- 以审批门与重试机制管理长时运行的编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: Aixle Flow is the layer above the agent — the Kanban board, the workflow
> L37: - **Container-isolated** agent execution (Claude Code, Cursor CLI, Codex, Gemini CLI, Antigravity CLI, Grok CLI, Ki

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60a7ef6f637e` · [字段定义](../../DATASET.md)*
