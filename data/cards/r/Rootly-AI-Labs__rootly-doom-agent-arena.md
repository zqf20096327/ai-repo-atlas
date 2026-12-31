# Rootly-AI-Labs/rootly-doom-agent-arena

⭐ 19 · C · 推送 2026-12-28 · [GitHub](https://github.com/Rootly-AI-Labs/rootly-doom-agent-arena) · 组织维护

**MCP 驱动的 Doom 模型对战评测场：实时对比 LLM 表现**

Rootly AI Labs 维护的模型对战基准：两个 MCP 代理各控一名玩家在 Doom 中实时对决，模型不直接驱动帧级输入，而是通过 MCP 提交高层路线计划（目标、推理、有序地图单元格），Doom 执行底层移动、瞄准与射击。每轮记录 prompts、events.jsonl、stats.json 等工件，输出胜率、决策速度、命中率、伤害差与成本效率等指标。附带 Jev 基线模式与历史榜单数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 控制分割设计：模型提交高层路线计划，引擎执行底层操作
- 记录 MCP 延迟、意图生命周期等遥测的统计层
- 榜单含胜率、决策速度、命中率、伤害差与单位成本胜率指标
- 提供 Jev-only 基线与可复检的每轮工件输出

## 适用场景

- 对比不同 LLM 在实时决策任务中的表现
- 研究模型决策延迟与胜负的关系
- 复现或扩展模型对战评测方法学

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Benchmark model duels in Doom.
> L84: Each duel runs with two separate MCP agents, one for `player_1` and one for `player_2`. The browser starts a round,

## 星数曲线

```mermaid
xychart-beta
    title "Rootly-AI-Labs/rootly-doom-agent-arena 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-02 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `329589c2f936` · [字段定义](../../DATASET.md)*
