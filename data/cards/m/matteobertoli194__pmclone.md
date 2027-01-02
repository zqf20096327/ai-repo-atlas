# matteobertoli194/pmclone

⭐ 4 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/matteobertoli194/pmclone) · 个人维护

**从链上数据复原并回测 Polymarket BTC 5 分钟市场交易者策略**

pmclone 从公开链上数据重建 Polymarket BTC 5 分钟 Up/Down 市场中每个钱包的交易、逐秒市场状态与利润，用三周窗（选择/确认/画像）加 Benjamini-Hochberg 校正与 bootstrap 区间筛选持续盈利钱包，并做聚类分型、基率检验与官方 PnL 交叉验证。附带的 web 应用可分析任意交易者。次要部分用机器学习克隆 taker 机器人行为并检验其盈利性，以 CLI 形式提供 study/baserate/crosscheck/batch 等子命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三周窗设计与 BH 多重检验校正筛选持续盈利钱包
- pmclone baserate 基率检验：12,097 个已结算市场的 Clopper-Pearson 区间
- 与 Polymarket 官方 /v2/user-pnl 序列交叉验证（相关系数 0.998）
- 克隆 30 个 taker 机器人并输出 F1 保真度与盈利检验

## 适用场景

- 研究 Polymarket BTC 5 分钟市场的盈利策略类型
- 检验特定交易者的策略、PnL 来源与置信区间
- 用历史成交数据回测模仿机器人行为的可行性

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: pmclone rebuilds, from public on-chain data only, every trade of every wallet in these markets, the market state at
> L178: Can a model learn a bot's behaviour from its public fills and make money with it? Short answer: it can learn *when

## 星数曲线

```mermaid
xychart-beta
    title "matteobertoli194/pmclone 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9616ac5795f4` · [字段定义](../../DATASET.md)*
