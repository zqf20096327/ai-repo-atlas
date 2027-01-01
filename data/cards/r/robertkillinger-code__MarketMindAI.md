# robertkillinger-code/MarketMindAI

⭐ 4 · Python · 推送 2026-12-29 · [GitHub](https://github.com/robertkillinger-code/MarketMindAI) · [官网](https://marketmind-ai-results.pages.dev/) · 个人维护

**股价预测实验台：ML 对比无变化基线并公开记分**

作者 Robert Killinger 构建的个人预测研究系统：在结果揭晓前记录每个预测，等目标交易日收盘后与 no-change 基线比较误差，按股票与期限分别选模（随机森林/XGBoost/Ridge 等），并有五个 AI 经理的模拟纸面交易联赛。公开仓库提供治理演示、AI 委员会模拟与离线示例（仅标准库即可运行），模型竞赛需安装可选依赖并用 SQLite 存储结果；托管系统的数据源、凭证与生产作业保持私有，全部交易为模拟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测在结果未知前登记，收盘后与 no-change 基线对比误差
- 每晚最多 25 个假设、100 个配置的自动化研究工作流（容量上限）
- 由监督者加四个 agent 组成的研究流程，含审计轨迹与弃权决策
- 完整竞赛运行加入随机森林、XGBoost 与集成模型

## 适用场景

- 查看各股票上 ML 模型是否跑赢 no-change 基线的公开记分板
- 运行模型晋升与回滚的治理演练
- 观察五个 AI 经理如何用预测做模拟交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: I built MarketMind to follow that question from raw market observations to a public scorecard. It records each forec
> L34: One model can earn its place on one ticker and lose it on another. In the historical run through December 14, 2026,

## 星数曲线

```mermaid
xychart-beta
    title "robertkillinger-code/MarketMindAI 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e1e9c1b30d6` · [字段定义](../../DATASET.md)*
