# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**为 tscircuit 贡献者生成每周贡献概览与 AI 月度变更日志**

面向 tscircuit 组织的贡献跟踪仓库：每周扫描组织内全部 PR，用 LLM 对每个 Diff/PR 生成摘要并分类打分（1-3 星，4-5 星需人工评审），将结果组织为贡献者表格、按仓库/贡献者的 PR 图表与评分赞助明细发布到网站；changelogs 目录存放 AI 生成的月度变更日志。贡献按周折算赞助金额（一星 $70 至三星 $200），评分规则对文档/CI 修复、依赖升级等设上限或零分。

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

- LLM 扫描并摘要 tscircuit 组织的全部 PR
- AI 自动按 1-3 星评级，4-5 星需人工评审
- 输出贡献者表格、Mermaid 饼图、SPR 审查比例等图表
- 贡献星级与月度赞助金额挂钩

## 适用场景

- 查看自己在 tscircuit 的每周贡献评分与赞助星级
- 浏览各仓库 PR 的影响分类与摘要
- 查阅组织月度 AI 变更日志

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Generates weekly contribution overviews for tscircuit contributors. Check out all
> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring

## 星数曲线

```mermaid
xychart-beta
    title "tscircuit/contribution-tracker 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d88796a33a51` · [字段定义](../../DATASET.md)*
