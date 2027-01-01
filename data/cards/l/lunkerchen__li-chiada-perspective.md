# lunkerchen/li-chiada-perspective

⭐ 11 · MIT · 推送 2026-06-20 · [GitHub](https://github.com/lunkerchen/li-chiada-perspective) · 个人维护 · 中文 README

**为 Hermes Agent 提供李佳達决策框架与 78 个思考习惯的技能包**

一个 Hermes Agent 的 perspective skill：将李佳達的决策框架（5 个核心心智模型、7 条决策启发式）与 Minerva 大学 78 个思考习惯方法论合并为 SKILL.md，通过 agentic protocol 自动将问题路由到对应思考习惯，覆盖信息核验、问题分析、决策建议、系统分析、职业规划五类场景。依赖 Hermes Agent，将技能放入 ~/.hermes/skills 目录后在对话中以中文或英文触发词激活。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个核心心智模型与 7 条决策启发式
- 78 个 Minerva 思考习惯按四类组织（批判性思维 29、问题解决 10、复杂系统 22、决策 17）
- agentic protocol 自动路由问题到对应思考习惯
- 引用 15 份原始资料（书籍、播客、媒体访谈）

## 适用场景

- 让 AI agent 用特定思考习惯分析问题、评估信息可信度
- 做决策时生成决策矩阵与风险清单
- 做系统分析找出干预点
- 职业规划时获得方向与行动计划

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: A Hermes Agent perspective skill that merges **Li Chia-Ta's (李佳達) decision-making frameworks** with the **Minerva Un
> L25: ├── SKILL.md                    # Core skill (21KB) — role-playing + 5 models + 78 habits integration
> L34: - Hermes Agent installed

## 星数曲线

```mermaid
xychart-beta
    title "lunkerchen/li-chiada-perspective 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-28 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8fe95ec51ecb` · [字段定义](../../DATASET.md)*
