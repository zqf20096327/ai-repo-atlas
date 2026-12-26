# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**为 tscircuit 项目生成 LLM 驱动的贡献者周报与评分**

为 tscircuit 组织生成每周贡献总览：扫描组织内全部 PR，由 LLM 逐条生成摘要并按影响属性分类评分，汇总为图表与表格发布到网站，另在 changelogs 目录存放 AI 生成的月度 changelog。评分与赞助挂钩：每周评定 1-3 星，按四周中位数计算月度赞助金额；4-5 星评分需人工复核。提供 GitHub Actions 的 Sponsorship Payouts 工作流用于发放月度赞助，需管理员预先配置受保护环境。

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

- LLM 扫描并摘要组织内全部 PR，按属性分类评分
- 每周 1-3 星评分与月度赞助金额联动（1星$70/2星$135/3星$200）
- AI 自动评定 1-3 星，4-5 星需人工复核
- 输出按仓库/贡献者维度的图表、表格与月度 changelog

## 适用场景

- 跟踪 tscircuit 组织内各成员每周的贡献量与影响分级
- 按评分结果计算并发放月度赞助
- 在 changelogs 中查阅 AI 生成的月度变更记录

## 场景标签

 · 领域:开发协作/开源社区运营

## 证据(README 行号)

> L5: Generates weekly contribution overviews for tscircuit contributors. Check out all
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `768ccf9ab9d3` · [字段定义](../../DATASET.md)*
