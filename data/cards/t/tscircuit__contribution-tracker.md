# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**用 LLM 生成开源项目贡献者周度贡献概览与评分**

面向 tscircuit 组织的自动化贡献追踪工具：扫描组织内全部 PR，由 LLM 生成摘要并将每个 Diff/PR 分类为 Major/Minor/Tiny 等属性进行评分，汇总为图表和表格发布到网站。评分与赞助挂钩，每周 1-3 星，按月折算为 $70-$200 的赞助金额；4-5 星评级需人工审核。输出包括贡献者概览、按仓库/贡献者的 PR 统计、评审比率（SPR）和月度 changelog，支持通过 GitHub Actions 执行赞助打款流程。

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

- LLM 自动扫描并摘要组织内全部 PR
- 按 Major/Minor/Tiny 分类评分，输出 mermaid 图表与表格
- 贡献评分与赞助金额（每周 1-3 星）自动关联
- AI 生成月度 changelog 并存入 changelogs 目录

## 适用场景

- 自动生成开源组织周度贡献报告
- 按贡献评分发放赞助
- 追踪各仓库 PR 活动与评审情况

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring

## 星数曲线

```mermaid
xychart-beta
    title "tscircuit/contribution-tracker 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6025de37a17b` · [字段定义](../../DATASET.md)*
