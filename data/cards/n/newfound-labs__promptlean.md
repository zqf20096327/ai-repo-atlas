# newfound-labs/promptlean

⭐ 14 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/newfound-labs/promptlean) · [官网](https://newfound-labs.github.io/promptlean/) · 组织维护

**面向开发者与创作者的省 token 提示词开源库**

收录 120 条提示词、14 个类别，每条提供 Lean/Balanced/Max Quality 三个变体，按 token 预算（18–230）与场景选用。站点为纯 HTML/CSS/JS 静态页面，含 Playground 填槽、词级 diff、成本估算、模型×变体质量对比表（8 个前沿模型）；全部提示词以 JSON 端点提供 API 访问，CORS 开放；本地开发只需 clone 仓库后静态服务器打开。部署于 GitHub Pages。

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

- 120 条提示词 × 3 个 token 变体，平均节省 86% token
- 8 个前沿模型的 Model × Variant 质量对比与推荐变体
- 无鉴权 JSON API 端点开放全部提示词数据
- Pure HTML+JS 无构建步骤，GitHub Pages 部署

## 适用场景

- 在上下文窗口紧张或大批量 API 调用时选用 Lean 变体提示词
- 按类别查找代码评审、SQL 优化、简历修改等任务提示词
- 通过 JSON API 把提示词数据接入自己的应用
- 提交 PR 贡献新提示词或社区变体

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L19: PromptLean is a curated, open-source library of 120 prompts across 14 categories — from code review and SQL optimiz
> L123: |Tool|Free|Open source|Token variants|Model benchmarks|14+ categories|

## 星数曲线

```mermaid
xychart-beta
    title "newfound-labs/promptlean 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-13 15 → 2027-01-02 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b2174c5ce6eb` · [字段定义](../../DATASET.md)*
