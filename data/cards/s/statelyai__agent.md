# statelyai/agent

⭐ 511 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/statelyai/agent) · [官网](https://stately.ai/docs/agents) · 组织维护

**给开发者用 XState 状态机约束 LLM agent 行为的 TypeScript 库**

在 XState 之上添加模型请求与决策能力的库：状态机拥有控制流，模型只能提出事件、由机器的 guard 决定是否合法。提供无 API key 的不变量证明（canReach）、基于事件日志的恢复/重放（runAgent snapshot/replay）、以及新旧代码行为对齐检查（checkParity/compareRuns）。支持 ReAct、RAG、supervisor 等模式模板，可将既有 while 循环 agent 改造为机器。核心不直接依赖 AI SDK，通过可插拔 executor 接入模型。2.0 版本处于 alpha，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无模型调用即可做规则证明与测试（sentinel 状态 + canReach）
- 事件日志支持暂停恢复与确定性重放
- 可选接入 Vercel AI SDK、OpenAI SDK、TanStack AI 三种 executor
- 附带 loop-to-machine 等编码 agent 技能，用于迁移既有代码

## 适用场景

- 给 LLM agent 加上状态机控制流，防止模型执行非法动作
- 对既有 agent 做行为验证与渐进迁移（strangler-fig 改造）
- 需要可恢复、可重放的长时间运行 agent 流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent logic as state machines: deterministic, inspectable, resumable, runs anywhere. The machine owns control flow; 
> L15: Stately Agent adds model requests and decisions to XState:
> L17: - The machine defines what the agent can do.

## 星数曲线

```mermaid
xychart-beta
    title "statelyai/agent 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 482 --> 513
    line [484, 485, 484, 495, 500, 501, 504, 505, 507, 508, 509, 511, 511]
```

2026-11-01 484 → 2026-12-04 511（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8148ad1830d8` · [字段定义](../../DATASET.md)*
