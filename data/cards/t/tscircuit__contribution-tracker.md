# tscircuit/contribution-tracker

⭐ 26 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tscircuit/contribution-tracker) · [官网](https://contributions.tscircuit.com) · 组织维护

**为 tscircuit 贡献者生成周度贡献概览与赞助评级的工具**

面向 tscircuit 组织的贡献追踪项目：扫描组织内所有 PR，经 LLM 生成摘要并将每个 Diff/PR 分类为若干评分属性，汇总为图表与表格发布到网站。贡献按周评 1-3 星，月中位数决定月度赞助金额（一星 $70 至三星 $200）。README 主体为自动生成的周度概览内容（贡献者表、按仓库/按贡献者的 PR 列表），含 AI 评分说明与运营付款流程；本地运行指向 Development 章节，README 未给出具体安装命令。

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

- 扫描 tscircuit 组织全部 PR 并由 LLM 生成摘要与分类
- AI 自动给 PR 评 1-3 星，4-5 星需人工审核
- 贡献评分与赞助金额挂钩并支持 Actions 一键批量付款
- 输出按仓库与按贡献者组织的图表、表格与月度 changelog

## 适用场景

- 查看我在 tscircuit 各仓库的每周贡献评分
- 组织按贡献数据发放月度赞助
- 浏览各仓库 PR 的 AI 摘要与影响分级

## 场景标签

 · 领域:开源社区运营/开发者工具

## 证据(README 行号)

> L9: - All PRs in the tscircuit org are scanned/summarized via an LLM
> L10: - The LLM classifies each Diff/PR as into a set of attributes for scoring
> L17: Contributions earn **one to three sponsorship stars per week**. The median rating across **four to five Wednesday–T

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f8b47bf09f64` · [字段定义](../../DATASET.md)*
