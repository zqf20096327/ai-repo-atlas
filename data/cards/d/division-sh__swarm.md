# division-sh/swarm

⭐ 25 · Go · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/division-sh/swarm) · [官网](https://www.division.sh) · 组织维护

**多智能体系统的确定性运行时：用 YAML 声明持久化 agent 编排**

以单个 Go 二进制发布的多智能体运行时平台：将工作建模为实体在用户声明的状态机中流转，由确定性引擎负责调度、隔离、计费、持久化与崩溃恢复，LLM 仅在受限会话中推理并产出事件，路由决策不由模型做出。条件表达式使用 CEL，事件全部持久化因而可重放、可审计、可分叉重跑；人工审批作为一等事件参与者。默认本地 SQLite，生产可选 Postgres，支持多种 LLM 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 YAML 状态机，路由由确定性代码而非 LLM 决定
- 事件溯源：任意运行可逐轮重建、审计或从检查点恢复
- 运行可从历史任意点分叉，用于反事实对比与迭代
- 实体级 Docker 工作区实现文件系统与进程隔离

## 适用场景

- 长时间运行、需崩溃恢复的批量 agent 工作流
- 需要审计与重放能力的 agent 生产部署
- 人工审批节点嵌入自动化流程
- 多 agent 协作时隔离各自上下文与工作目录

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Swarm runs fleets of LLM agents as a durable, stateful system. You declare it in YAML and a deterministic engine ru
> L16: More than a simple orchestrator that decides which agent runs next, Swarm runs the system around it. Work is modele
> L18: Single Go binary, local/dev SQLite by default with Postgres as a production opt-in. Multiple LLM backends ship toda

## 星数曲线

```mermaid
xychart-beta
    title "division-sh/swarm 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `041ae358b119` · [字段定义](../../DATASET.md)*
