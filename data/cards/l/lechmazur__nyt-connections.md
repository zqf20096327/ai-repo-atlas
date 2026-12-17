# lechmazur/nyt-connections

⭐ 253 · Python · 推送 2026-12-15 · [GitHub](https://github.com/lechmazur/nyt-connections) · 个人维护

**用 940 个扩展版 NYT Connections 谜题评测 LLM 的基准**

该项目提供一个 LLM 基准：将 NYT Connections 谜题扩展，每个谜题额外加入最多四个干扰词（经校验不属于任何原有类别），测试模型在组合歧义下的词语联想推理，考察词汇与文化知识、文字游戏识别、全局约束求解与抗干扰能力。提供 940 题排行榜、quadratic-v1 计分（精确分组数的平方占比）、成本估算与模型对比图表，并声明该基准不覆盖软件工程等能力。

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

- 940 个加干扰词的 NYT Connections 谜题
- quadratic-v1 计分：按精确分组数 (g/4)² 计分
- 排行榜含得分、完全解出数、最新 100 题得分与成本估算
- 提供模型间代际对比与 token 用量分析

## 适用场景

- 测试不同 LLM 在词语联想与文字游戏上的推理表现
- 对比模型新旧版本在同类谜题上的得分变化
- 估算模型跑完该基准的成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark evaluates large language models (LLMs) using 940 NYT Connections puzzles, with additional words inclu
> L13: Headline results use quadratic-v1 scoring: a puzzle with `g` exact groups
> L42: The main board includes only models that completed all 940 puzzles.

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/nyt-connections 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-10", "2026-12-17"]
    y-axis "stars" 249 --> 254
    line [250, 251, 253, 252, 253, 253]
```

2026-11-18 250 → 2026-12-17 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `999c677ca069` · [字段定义](../../DATASET.md)*
