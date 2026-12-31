# rodmena-limited/stabilize

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/rodmena-limited/stabilize) · [官网](https://stabilize.readthedocs.io) · 组织维护

**面向 Python 的持久化 DAG 工作流引擎，适合 Agent 系统**

一个以队列与状态机为核心的 Python 工作流执行库：用户把工作描述为 DAG 阶段图，引擎并行执行、每步落库，崩溃后从最后存储的步骤恢复，可选事件溯源用于审计与回放。可嵌入式运行于 SQLite，或以 PostgreSQL 支撑多 worker，无需独立服务器或调度器。README 以构建 agentic 工作流为主线，内置 LLM 工具包（OpenAI 格式客户端、ReAct 循环、人工审批、进度流）与 28/43 控制流模式，要求 Python ≥3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步数据库事务提交，崩溃后从已存储步骤续跑，agent 保留已付费的模型调用
- 实现 van der Aalst 43 种控制流模式中的 28 种（k-of-n join、竞速、有界循环、互斥等）
- 内置 agentic 工具包：OpenAI 格式 chat 客户端、AgentLoopTask、持久化审批、进度流
- 附 stabilize prompt 命令生成面向编码 agent 的完整 API 参考

## 适用场景

- 为长时间运行、含昂贵外部调用的 LLM agent 系统提供崩溃恢复
- 构建带人工审批门与并行研究分支的多 agent 工作流
- 单进程 SQLite 嵌入式流水线或多 worker PostgreSQL 部署

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Stabilize is a durable workflow engine for Python. You describe work as a
> L11: It suits **agentic systems** well, because LLM agents run for a long time, make
> L70: **A toolkit for agents is included.** It has a chat client for any

## 星数曲线

```mermaid
xychart-beta
    title "rodmena-limited/stabilize 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-12-02 88 → 2026-12-31 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e4f92ca07770` · [字段定义](../../DATASET.md)*
