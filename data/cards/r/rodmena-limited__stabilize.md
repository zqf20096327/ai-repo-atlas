# rodmena-limited/stabilize

⭐ 88 · Python · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/rodmena-limited/stabilize) · [官网](https://stabilize.readthedocs.io) · 组织维护

**为开发者提供的 Python 持久化 DAG 工作流引擎，内置 agent 工具包**

面向 Python 的队列式持久化工作流引擎：以有向图组织 stage，支持并行执行、崩溃后从提交状态恢复、消息去重与事件审计回放；嵌入式运行于 SQLite 或多节点 PostgreSQL，无需独立服务器。内置 agentic 工具包（OpenAI/Ollama 兼容的 LLMClient、ReAct AgentLoopTask、人工审批门、事件流），文档面向 AI coding agent 提供自述参考文件。需要 Python 3.11+，恢复清扫需显式开启，且仅覆盖 24 小时内的工作流（默认）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单事务提交状态+消息+去重记录，崩溃后精确恢复
- 实现 van der Aalst 工作流模式子集：N-of-M join、竞争、有界循环、里程碑
- 内置 agent 工具包：ReAct 工具调用、HITL 审批、进度流式、fan-in reducer
- 提供 stabilize prompt 生成供 coding agent 使用的 API 参考

## 适用场景

- 构建多 agent 研究流水线（并行、仲裁、人工审批）
- 长时运行 LLM 任务崩溃后从断点恢复
- 需要审计与回放的有状态业务流水线

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Stabilize is a durable workflow engine for Python. You describe work as a
> L73: **Agents are first-class.** A small, dependency-light toolkit ships with the
> L78: **It stays out of your way.** Stabilize is a library. Import it, point it at a

## 星数曲线

```mermaid
xychart-beta
    title "rodmena-limited/stabilize 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-01"]
    y-axis "stars" 86 --> 89
    line [88, 87, 88, 87, 88, 88]
```

2026-10-29 88 → 2026-12-01 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4b0dc967f8b8` · [字段定义](../../DATASET.md)*
