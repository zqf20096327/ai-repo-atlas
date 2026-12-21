# lechmazur/nyt-connections

⭐ 254 · Python · 推送 2026-12-17 · [GitHub](https://github.com/lechmazur/nyt-connections) · 个人维护

**用 940 个扩展版 NYT Connections 谜题评测 LLM 推理的基准**

该基准将 NYT Connections 谜题扩展（每题加入最多四个经校验的干扰词）来评测 LLM 的言语联想推理，测试词汇与文化知识、文字游戏识别与抗干扰能力。采用 quadratic-v1 部分得分制（每找对一个组按平方计分），维护覆盖 151 个模型、940 题的排行榜，并报告完全解题数、成本估算与新旧模型对比。README 明确说明其不是通用智能的综合度量。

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

- 940 个扩展谜题，每题加入经校验不匹配原分类的干扰词
- quadratic-v1 部分得分制：完全组数按平方贡献分数
- 排行榜记录得分、完全解题数与标准价格成本估算
- 提供新旧模型版本间的组级错误对比方法

## 适用场景

- 想比较各 LLM 在词语联想推理上的表现
- 评估推理模式（high/max reasoning）对解题得分的影响
- 估算在不同模型上运行评测的标准价格成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This benchmark evaluates large language models (LLMs) using 940 NYT Connections puzzles, with additional words inclu
> L5: To increase difficulty compared to standard NYT Connections puzzles, Extended Connections adds up to four extra tric

## 星数曲线

```mermaid
xychart-beta
    title "lechmazur/nyt-connections 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 251 --> 255
    line [253, 252, 253, 254, 254]
```

2026-11-22 253 → 2026-12-21 254（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `94bb95213ba6` · [字段定义](../../DATASET.md)*
