# lechmazur/nyt-connections

⭐ 255 · Python · 推送 2026-12-21 · [GitHub](https://github.com/lechmazur/nyt-connections) · 个人维护

**用 940 个扩展版 NYT Connections 谜题评测 LLM 的基准**

以 NYT Connections 谜题为基础的 LLM 推理评测基准：在 940 个谜题中每题加入最多四个额外干扰词，检验模型在组合歧义下的语言联想推理，包括词汇与文化知识、文字游戏识别与抗诱饵能力。采用 quadratic-v1 部分得分计分（精确组数平方/16），发布覆盖 150+ 模型的排行榜、各模型完全解题数、平均输出 token 与成本估算。README 声明该基准不构成通用智能的全面度量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 940 个扩展谜题，每题附加最多四个经验证的干扰词
- quadratic-v1 计分：0/1/2/3/4 组分别得 0%/6.25%/25%/56.25%/100%
- 排行榜含得分、完全解题数、输出 token 与单题成本估算
- 包含 Mistral、Amazon、Gemini 等专项模型对比图表

## 适用场景

- 对比不同 LLM 在词汇联想与文字游戏推理上的表现
- 评估同一模型不同推理强度设置的得分差异
- 估算模型在推理任务上的输出 token 与成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark evaluates large language models (LLMs) using 940 NYT Connections puzzles, with additional words inclu
> L13: Headline results use quadratic-v1 scoring: a puzzle with `g` exact groups

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/nyt-connections 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 251 --> 256
    line [253, 252, 253, 254, 255, 255]
```

2026-11-25 253 → 2026-12-24 255（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cb8c69c2c3c2` · [字段定义](../../DATASET.md)*
