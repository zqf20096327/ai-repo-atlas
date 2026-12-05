# lechmazur/nyt-connections

⭐ 252 · Python · 推送 2026-12-02 · [GitHub](https://github.com/lechmazur/nyt-connections) · 个人维护

**用940个扩展版NYT Connections谜题评测LLM词语关联推理**

基于NYT Connections字谜构建的LLM评测基准：在原谜题基础上为每题添加至多4个不匹配任何类别的干扰词，考察词汇文化知识、文字游戏识别、全局约束求解与抗诱导能力。README给出940题完整排行榜、最新100题榜、成本与输出token对比图表，并说明二次方计分规则（g/4）²与图表 suppression 政策。README明示它并非通用智能的综合度量，不直接测试软件工程等技能。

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

- 940个谜题，每题添加至多4个经验证的干扰词
- quadratic-v1计分：0-4组对应0%至100%的平方梯度
- 完整排行榜（146个模型条目）与最新100题榜单
- 输出token用量与按标准价格的每题成本对比

## 适用场景

- 对比不同LLM在词语关联推理任务上的表现
- 查看各模型在此基准上的解题率与推理成本
- 跟踪同一模型系列新旧版本的得分变化

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark evaluates large language models (LLMs) using 940 NYT Connections puzzles, with additional words inclu
> L7: It is a focused test of verbal associative reasoning under combinatorial

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/nyt-connections 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-29", "2026-12-05"]
    y-axis "stars" 247 --> 254
    line [250, 248, 250, 251, 253, 252, 252]
```

2026-11-02 250 → 2026-12-05 252（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ba30b8baa7e5` · [字段定义](../../DATASET.md)*
