# livesport/homer

⭐ 4 · Kotlin · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/livesport/homer) · [官网](https://livesport.github.io/homer/) · 组织维护

**编码 Agent 的后台运行编排平台：队列、锁、花费上限与人工介入**

Homer（Hub for Orchestrating Managed Execution Runs）是一个用于运行无人值守 Agent 任务的平台：用户以 agent.yaml 描述步骤清单，通过 HTTP、cron 或 MCP 工具触发，Homer 在独立工作区后台运行，保留日志、产物与成本记录，并逐步生成 OpenTelemetry 追踪。它自身不内置编码 Agent 或图工作流引擎，而是把 Claude Code、Codex、opencode、LangGraph 作为步骤运行在其内；提供队列、锁、并行上限、LLM 花费上限、运行中人工问答（questions inbox）、检查点恢复与 Web 控制台。Quick start 需要 Docker Compose，提供 ghcr 发布镜像（多架构、cosign 签名），也可加 build overlay 从源码构建。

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

- 以 agent.yaml 定义步骤清单，经 HTTP/cron/MCP 触发后台运行
- 8 种命令类型，含 !<claude>/<codex>/<opencode>/<langgraph> 步骤
- 护栏机制：锁策略、并行上限、LLM 花费上限与持久成本账本
- human-in-the-loop：运行中途向操作者提问并从检查点恢复

## 适用场景

- 同时无人值守运行数十个编码 Agent 并统一排队加锁
- 流水线中在关键决策点暂停等待人工确认后继续
- 对 Agent 运行做预算控制与逐步骤成本追踪

## 场景标签

`工作流自动化` `LLM 可观测性` · 领域:效率与自动化

## 证据(README 行号)

> L35: needed. Homer is a platform for building these factories, and it owns the
> L40: coding agent of its own and no graph workflow engine. The harnesses that
> L39: Homer has never set out to reinvent the wheel, and it won't. It ships no


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `237b567b7163` · [字段定义](../../DATASET.md)*
