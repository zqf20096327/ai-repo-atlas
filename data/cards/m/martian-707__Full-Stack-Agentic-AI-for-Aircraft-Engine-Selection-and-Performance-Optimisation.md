# martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation

⭐ 5 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation) · 个人维护

**面向机队初步研究的飞机发动机选型决策支持应用**

Vector 707 是本地运行的决策支持应用，面向初步机队研究：将飞机与发动机参考数据与用户输入的飞行任务结合，按额定推力筛选有公开记录的空客/波音发动机配对，比较任务成本与 CO₂ 排放，并做燃油价格敏感性与 Pareto 前沿分析；每次分析暴露所用工具、输入假设与来源链接。默认 agent 使用监督意图分类器与状态化工具策略，可选接入本地 Ollama 模型做工具调用。提供单文件 HTML 离线版与 Node.js 服务器版（SQLite、HTTP API），绑定 loopback 仅供单用户研究，禁止用于签派、认证或飞行计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个机型、52 组发动机配对的筛选目录与条件筛查
- 成本与 CO₂ Pareto 前沿分析及燃油价格敏感性测试
- 可选本地 Ollama 工具调用，模型不可用时回退本地工具策略
- 导出 HTML 报告/CSV/JSON，暴露 agent 执行轨迹

## 适用场景

- 为指定推力等级筛选有记录的发动机配对方案
- 比较不同发动机方案在假设成本与排放下的取舍
- 测试燃油价格变化是否会改变首选方案
- 在任务假设变化下审查备选目标下的推荐结果

## 场景标签

 · 领域:航空工程/决策支持

## 证据(README 行号)

> L5: Vector 707 is a local decision-support application for preliminary fleet studies. It combines aircraft and engine re
> L67: The default agent uses a small supervised intent classifier, explicit field parsing and a state-dependent tool poli

## 星数曲线

```mermaid
xychart-beta
    title "martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-19 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `997638d8e994` · [字段定义](../../DATASET.md)*
