# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**用 LLM 为 tscircuit 组织生成每周贡献概览与赞助评级**

tscircuit 组织的贡献追踪项目：自动扫描组织内所有 PR，经 LLM 摘要并按属性分类打分，将结果组织为图表与表格发布到贡献概览网站，并生成月度 changelog。贡献按周评 1-3 星，中位数决定月度赞助金额（1 星 $70 至 3 星 $200）；4-5 星评级需人工审核。评分规则排除依赖升级、琐碎维护等无实质影响项。仓库以生成报告为主，本地运行指引指向 Development 章节。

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

- LLM 扫描并摘要组织内全部 PR，按属性分类打分
- 周度 1-3 星评级与月度赞助金额挂钩（$70/$135/$200）
- 输出贡献者表格、按仓库/贡献者的 PR 图表与 SPR 指标
- 自动生成月度 changelog（changelogs 目录）

## 适用场景

- 查看自己在 tscircuit 各仓库的周度贡献与评级
- 开源组织按 AI 评分发放贡献者赞助金
- 追踪组织内各仓库的 PR 活动与评审情况

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring

## 星数曲线

```mermaid
xychart-beta
    title "tscircuit/contribution-tracker 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `461d011e6af4` · [字段定义](../../DATASET.md)*
