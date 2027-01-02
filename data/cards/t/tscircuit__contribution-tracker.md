# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**用 LLM 为 tscircuit 项目生成贡献者周报与赞助评分**

tscircuit 组织的贡献追踪仓库：扫描组织内全部 PR，由 LLM 生成摘要并按属性分类打分，汇总为图表、贡献者表格与每周 Overview，另生成月度 Changelog。评分与赞助挂钩，每周 1-3 星，按月折算为 $70/$135/$200 赞助金额；PR 评分由 AI 自动给出 1-3 星，4-5 星需人工审核。可通过 GitHub Actions 发起赞助付款流程，本地运行需参见 Development 章节（README 未给出具体安装命令）。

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
- AI 自动 1-3 星评级，4-5 星需人工审核
- 评分与月度赞助金额直接挂钩（1/2/3 星对应 $70/$135/$200）
- 生成周度 Overview（mermaid 图表、贡献者表）与月度 Changelog

## 适用场景

- 跟踪 tscircuit 组织各仓库的每周贡献情况
- 按贡献评分自动发放开源赞助
- 查阅 AI 生成的月度项目变更日志

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring
> L67: > Note: AI evaluates PRs and assigns 1-3 star ratings automatically. 4 and 5 star ratings require manual staff revi

## 星数曲线

```mermaid
xychart-beta
    title "tscircuit/contribution-tracker 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b99c94d828e0` · [字段定义](../../DATASET.md)*
