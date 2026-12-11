# frontsteplabs/promptlean

⭐ 15 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/frontsteplabs/promptlean) · [官网](https://frontsteplabs.github.io/promptlean/) · 组织维护

**面向开发者/创作者的省 token 提示词库（120 条×3 变体）**

开源提示词集合站：120 条提示词覆盖 14 个类别（代码、数据、写作、职业、心理健康等），每条提供 Lean/Balanced/Max Quality 三档 token 变体，声称平均节省 86% token。每条提示词附 8 个前沿模型的质量评分矩阵与推荐变体；站点为纯 HTML/CSS/JS 无构建步骤，数据存于 prompts.json 并提供免鉴权 JSON API（CORS 开放）。提示词部分改编自 awesome-chatgpt-prompts 等开源集合并附归属说明。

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

- 120 条提示词，每条含 Lean/Balanced/Max Quality 三档变体
- Model × Variant 质量评分矩阵，覆盖 8 个前沿模型
- 免鉴权 JSON API，CORS 开放，可直接作为数据源使用
- 含 Playground、词级 Diff、成本估算、工作流导航等功能页

## 适用场景

- 为高容量 API 调用挑选省 token 的精简提示词
- 按类别查找代码审查、SQL 优化、面试准备等场景提示词
- 对比不同模型在各提示词变体上的质量得分
- 通过 JSON API 将提示词集成到自己的工具中

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L19: PromptLean is a curated, open-source library of 120 prompts across 14 categories — from code review and SQL optimiz
> L23: Every prompt ships with **three variants**:
> L95: All prompts include notes and quality benchmarks for 8 frontier models:

## 星数曲线

```mermaid
xychart-beta
    title "frontsteplabs/promptlean 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-10 15 → 2026-12-11 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5f675be7028f` · [字段定义](../../DATASET.md)*
