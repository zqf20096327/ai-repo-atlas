# Jeomon/Meta-Agent-with-More-Agents

⭐ 49 · Jupyter Notebook · 推送 2026-12-04 · [GitHub](https://github.com/Jeomon/Meta-Agent-with-More-Agents) · 个人维护

**多智能体任务编排框架：拆解复杂查询并分派给专职 agent**

该项目建设一个层级化多智能体工作流：Meta Agent 接收查询后将其拆解为子任务，按需分派给 ReAct Agent（调用工具）或 Chain of Thought Agent（迭代推理），并循环直至给出最终答案。Tool Agent 可在运行时动态创建、更新或删除工具，支持在工具失效或调试失败后移除。用户可提交自定义 agent 供 Meta Agent 评估调用。以 Python 项目形式提供，MIT 许可，依赖 requirements.txt 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Meta Agent 将复杂查询拆解为子任务并分派专职 agent
- Tool Agent 运行时动态创建/更新/删除工具
- 用户可提供自定义 agent，由 Meta Agent 评估采用
- ReAct（工具）与 CoT（推理）双路径处理

## 适用场景

- 将复杂查询自动拆解为多个子任务分别求解
- 让系统按任务类型自动选择工具调用或逐步推理
- 接入自己创建的 agent 参与任务分派

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Meta Agent with More Agents** is a project designed to dynamically delegate complex queries to specialized AI agen
> L44: - **Dynamic Task Delegation:** Automatically assigns sub-tasks to specialized agents based on task type and complex

## 星数曲线

```mermaid
xychart-beta
    title "Jeomon/Meta-Agent-with-More-Agents 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-27", "2026-12-28"]
    y-axis "stars" 48 --> 51
    line [49, 50, 49, 49]
```

2026-12-05 49 → 2026-12-28 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `716507b8a53e` · [字段定义](../../DATASET.md)*
