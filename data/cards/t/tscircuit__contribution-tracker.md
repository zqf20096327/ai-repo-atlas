# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**用 LLM 为 tscircuit 项目生成贡献者周报与赞助评分**

面向 tscircuit 组织的自动化贡献统计工具：扫描组织内全部 PR，用 LLM 对每个 Diff/PR 生成摘要并按属性分类打分，将 PR、摘要与分类结果整理成图表和表格，生成每周贡献概览页面与 AI 生成的月度 changelog。评分直接关联赞助金额（每周 1-3 星，1 星 $70 至 3 星 $200），4-5 星评分需人工复审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 扫描并摘要组织内全部 PR，自动分类打分
- 按仓库、贡献者维度生成 mermaid 图表与统计表格
- 贡献评分直接映射为每周赞助星级的计算规则
- AI 生成的月度 changelog 目录

## 适用场景

- 跟踪开源组织内各贡献者每周的 PR 产出与评分
- 根据贡献星级计算并发放月度赞助金
- 生成面向社区公开的贡献概览页面

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring
> L69: > Note: AI evaluates PRs and assigns 1-3 star ratings automatically. 4 and 5 star ratings require manual staff revi

## 星数曲线

```mermaid
xychart-beta
    title "tscircuit/contribution-tracker 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3fef052e3d73` · [字段定义](../../DATASET.md)*
