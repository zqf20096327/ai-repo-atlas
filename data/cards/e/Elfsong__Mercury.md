# Elfsong/Mercury

⭐ 87 · Jupyter Notebook · 推送 2026-12-26 · [GitHub](https://github.com/Elfsong/Mercury) · 组织维护

**面向代码 LLM 的代码效率基准（1,889 任务）**

Mercury 是面向 LLM 代码合成任务的代码效率基准，含 1,889 个不同难度级别的编程任务与测试用例生成器，可产出无限用例用于评估。评估基于时间效率指标 Beyond 与 Pass@1，输出按难度分层的 macro 均值。数据集发布于 HuggingFace，评测可经 BigCode harness 运行，也支持对已有生成结果存档做本地评估，无需模型 SDK 或 API key。论文被 NeurIPS 2024 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1,889 个多难度编程任务与无限测试用例生成器
- 以运行时间衡量代码效率的 Beyond 指标与分难度 macro 评分
- 支持对已有生成存档评估，无需模型 SDK 或 API key
- 可通过 BigCode evaluation harness 运行

## 适用场景

- 评估代码生成模型产出的运行效率
- 按 Easy/Medium/Hard 难度分层比较模型表现
- 离线复现评估已有模型采样结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: * Mercury is the first code efficiency benchmark designed for LLM code synthesis tasks.
> L9: * It consists of 1,889 programming tasks covering diverse difficulty levels, along with test case generators that pr

## 星数曲线

```mermaid
xychart-beta
    title "Elfsong/Mercury 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-04 87 → 2027-01-02 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5756625521b` · [字段定义](../../DATASET.md)*
