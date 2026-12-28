# TulipFarm/tulipfarm

⭐ 28 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/TulipFarm/tulipfarm) · [官网](https://tulipfarm.ai) · 组织维护

**自托管的 AI agent 工作区：共享表格与工作流加审批**

基于 TypeScript monorepo 的开源自托管工作区，让团队把 AI agent 接到共享表格、文件与工作流上运行：任务以行记录（如 TUL-042）分配给 agent，产生 run 状态流转，记录更新或发邮件前可设人工审批卡。包含 Tables/Agents/Skills/Workflows 等概念体系、字段规则与审批两级校验、Git 备份的配置历史（Soul），并带 Slack、Google Workspace、GitHub 等连接与 351 个 MCP 应用目录。需 Docker，支持本地、npm、源码与云版本；自托管为无支持模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录更新与邮件发送前的人工审批机制（字段规则+审批两级校验）
- 任务行驱动的 run 状态流转（queued/working/waiting/done/failed）
- 内置连接：Slack、Google Workspace、GitHub、Atlassian 及 351 个 MCP 应用目录
- Soul 提供 Git 备份的表格与 agent 定义历史

## 适用场景

- 让 agent 协助跟进销售线索，草稿审批后才写入表格
- 把重复业务流程固化为带审批步骤的工作流
- 团队自托管一套带权限与模型配额管理的 agent 工作区

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Run AI agents on your team's tables, files and workflows.** Give each agent access to the records it needs and cho
> L81: 3. **Create the agent.** Give it a name, instructions, a model, any **Skills** it needs and its allowed actions. Sa
> L124: A TypeScript monorepo using pnpm workspaces, Turborepo, and PostgreSQL with pgvector.

## 星数曲线

```mermaid
xychart-beta
    title "TulipFarm/tulipfarm 星数(近 9 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 29
    line [13, 14, 17, 20, 23, 25, 26, 27, 28]
```

2026-10-18 13 → 2026-12-28 28（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `721ee08ae1be` · [字段定义](../../DATASET.md)*
