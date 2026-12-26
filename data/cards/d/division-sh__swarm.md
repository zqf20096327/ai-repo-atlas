# division-sh/swarm

⭐ 26 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/division-sh/swarm) · [官网](https://www.division.sh) · 组织维护

**为开发者运行自治多智能体系统的持久化状态机平台**

以单个 Go 二进制运行 LLM 智能体集群：工作建模为实体经由 YAML 声明的状态机流转，确定性引擎负责状态持久化、路由、隔离、成本计量与崩溃恢复，LLM 不决定控制流。事件全部落盘，运行可回放、可从任意历史点分叉重跑；人工审批作为一等事件参与流程。默认 SQLite 存储，Postgres 为生产可选项；安装无需 Go 工具链。限制：流程不能在运行时被 LLM 重接，live 通道发送需各 provider 凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明状态机 + CEL 条件的确定性路由，控制环不含 LLM
- 事件溯源：全量持久化，支持逐轮回放、审计与任意点分叉重跑
- 按实体隔离的 Docker 工作区，智能体间不共享上下文窗口
- 单二进制分发，SQLite 默认、Postgres 生产可选

## 适用场景

- 长时间运行的自治智能体工作流，需要崩溃后从检查点恢复
- 需要完整审计与回放记录的多智能体业务流程
- 人工审批嵌入流程的多智能体自动化
- 以反事实方式重跑历史运行并对比不同策略结果

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The operating system for autonomous multi-agent systems.**
> L14: Swarm runs fleets of LLM agents as a durable, stateful system. You declare it in YAML and a deterministic engine ru
> L18: Single Go binary, local/dev SQLite by default with Postgres as a production opt-in. Multiple LLM backends ship toda

## 星数曲线

```mermaid
xychart-beta
    title "division-sh/swarm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `16cbb19beeea` · [字段定义](../../DATASET.md)*
