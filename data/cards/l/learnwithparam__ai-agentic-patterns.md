# learnwithparam/ai-agentic-patterns

⭐ 37 · Python · 推送 2026-12-03 · [GitHub](https://github.com/learnwithparam/ai-agentic-patterns) · [官网](https://www.learnwithparam.com/ai-bootcamp) · 个人维护

**面向开发者的 AI 智能体模式动手实验教程集**

以动手实验（lab）形式组织的教学材料：每个模式从一个会出错的现实任务出发，给出修复思路与可运行代码并用指标衡量改进。内容按基础模式、推理、记忆与知识、工具与 MCP、多智能体、安全与质量、上下文工程、常驻运行、生产化等章节编排，覆盖 prompt chaining、routing、ReAct、agentic RAG、multi-agent、guardrails、A2A 等 50 余个实验。通过 uv 管理环境并运行各模式，需自备模型 API key，`uv run verify` 重跑真实模型会产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 个智能体模式实验，每个含失败任务、修复思路与度量代码
- 覆盖基础、推理、记忆/RAG、MCP 工具、多智能体、安全、生产化九大章节
- uv sync 构建隔离环境，uv run lab <pattern> 直接运行单个实验
- uv run check 自检无需 key，uv run verify 用真实模型重测（产生费用）

## 适用场景

- 系统学习智能体编排模式并在本地跑通代码
- 为智能体应用选型时对比不同模式的效果差异
- 作为团队内训或工作坊的实验材料

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Each pattern starts with a job that goes wrong. Then one idea fixes it, and code counts the change.
> L8: You need uv and a model key.
> L14: uv run lab prompt-chaining naive

## 星数曲线

```mermaid
xychart-beta
    title "learnwithparam/ai-agentic-patterns 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-10 37 → 2026-12-09 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1bb65341734e` · [字段定义](../../DATASET.md)*
