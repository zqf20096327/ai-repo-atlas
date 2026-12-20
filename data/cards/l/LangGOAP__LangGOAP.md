# LangGOAP/LangGOAP

⭐ 10 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/LangGOAP/LangGOAP) · [官网](https://langgoap.dev) · 组织维护

**为 LangGraph agent 提供确定性目标导向规划层的 Python 库**

LangGOAP 将自然语言目标与一组 LangChain 工具编译为可执行的 LangGraph StateGraph：LLM 仅在 GoalInterpreter 中解析一次目标，此后由经典 A* 搜索生成工具调用序列，失败时通过黑名单机制自动重规划；支持 OR-Tools CP-SAT 约束精化、时间调度与多种可插拔规划策略。运行时为原生 LangGraph，checkpointing、streaming、interrupt() 与 LangSmith 追踪可直接使用。通过 pip 分发，提供四种接入方式与教程示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经典 A* 确定性规划，相同输入产出相同计划
- 失败时自动黑名单重规划，无需手写路由代码
- 计划编译为 LangGraph StateGraph，兼容 checkpointing/streaming/LangSmith
- OR-Tools CP-SAT 约束精化与 CP-SAT IntervalVar 时间调度

## 适用场景

- 让 agent 在硬约束（预算/时间窗）下按顺序选择工具完成任务
- 工具调用失败后自动换路径而非手工编写重试逻辑
- 在既有 StateGraph 中加入一个规划子图节点
- 从已录制的 agent 对话中学习工具前置/后置条件，脱离模型逐步决策

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: LangGOAP turns a goal and a set of LangChain tools into a compiled `StateGraph` that plans before it acts, replans 
> L33: - **The plan _is_ a `StateGraph`** — Every plan compiles to a real LangGraph graph, so checkpointers, stores, strea
> L116: - **`create_goap_agent`** — Natural-language goal plus LangChain tools.

## 星数曲线

```mermaid
xychart-beta
    title "LangGOAP/LangGOAP 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9c2d8b1dfbd5` · [字段定义](../../DATASET.md)*
