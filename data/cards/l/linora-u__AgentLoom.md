# linora-u/AgentLoom

⭐ 167 · Python · 推送 2026-12-24 · [GitHub](https://github.com/linora-u/AgentLoom) · [官网](https://github.com/linora-u/AgentLoom#readme) · 个人维护 · 中文 README

**多 Agent AI 应用的工作流编排框架，YAML 配置、可恢复、可审计**

AgentLoom 用 YAML 定义 Supervisor/Worker 多 Agent 工作流，每个 Agent 可在 smolagents 与 Pi 两种运行时间切换，Worker 以带 schema 校验的类型化工具形式被 Supervisor 调用。每次 Run 生成不可变 run_id、manifest、生命周期事件、审计记录与产物，支持断点恢复与 Goal Mode 长任务。提供 CLI（loom/agentloom）与 Python API，持久化队列经可选 DBOS extra 实现，当前 macOS 适配经过验证，Linux 的持久化执行未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Supervisor/Worker 可按 Agent 粒度选择 smolagents 或 Pi 运行时
- Worker 声明 Draft 2020-12 input/output schema，由运行时校验为可执行契约
- 每次 Run 生成不可变 run_id、manifest 与版本化生命周期事件，支持 checkpoint 恢复
- 可选 DBOS durable extra 提供持久化队列、重试与恢复（默认 SQLite）

## 适用场景

- 编排多个 LLM Agent 分工完成代码审查等阶段性任务
- 在同一工作流中混用两种 Agent 运行时的团队
- 需要运行证据、审计记录与断点恢复的长时 Agent 任务

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentLoom coordinates Agents while each runtime controls its own execution
> L14: loop. Define Worker interfaces and permissions in YAML, then use the CLI or
> L21: Set `agent_runtime: smolagents` or `agent_runtime: pi` in each Agent's YAML.

## 星数曲线

```mermaid
xychart-beta
    title "linora-u/AgentLoom 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 166 --> 169
    line [168, 167, 167]
```

2026-11-27 168 → 2026-12-26 167（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `397a2a8244d5` · [字段定义](../../DATASET.md)*
