# lechmazur/nyt-connections

⭐ 253 · Python · 推送 2026-12-11 · [GitHub](https://github.com/lechmazur/nyt-connections) · 个人维护

**用 940 个加难 NYT Connections 谜题评测 LLM 词语联想推理的基准**

以《纽约时报》Connections 字谜为载体的 LLM 基准：在原谜题上加入经校验的额外干扰词，构成 940 题（描述为 759 题）的扩展版本，测试词法与文化知识、文字游戏识别、全局约束求解与抗诱饵能力。采用 quadratic-v1 计分（猜对组数的平方/16），README 公布含 150 个模型的成绩榜、最新 100 题榜、成本估算及模型代际对比散点图。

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

- 940 个扩展谜题，每题加入最多 4 个经校验不落入原类别的干扰词
- quadratic-v1 计分：0/1/2/3/4 组对应 0%–100% 阶梯
- 主榜仅收录完成全部 940 题的模型，另设最新 100 题榜与成本图
- 提供模型代际对比、输出 token 用量与标准价成本估算

## 适用场景

- 测试我关注的大模型在词语联想推理上的表现
- 比较不同模型的成绩、推理 token 消耗与单题成本
- 了解各厂商新模型相比前代在该基准上的变化

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark evaluates large language models (LLMs) using 940 NYT Connections puzzles, with additional words inclu
> L7: It is a focused test of verbal associative reasoning under combinatorial
> L43: |Rank|Model|Score %|#Puzzles|

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/nyt-connections 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-10", "2026-12-14"]
    y-axis "stars" 249 --> 254
    line [250, 251, 253, 252, 253, 253]
```

2026-11-15 250 → 2026-12-14 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `94ef8f608bdd` · [字段定义](../../DATASET.md)*
