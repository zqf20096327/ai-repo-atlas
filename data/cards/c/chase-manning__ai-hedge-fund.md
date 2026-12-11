# chase-manning/ai-hedge-fund

⭐ 97 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/chase-manning/ai-hedge-fund) · 个人维护

**公开运行的 AI 交易实验：Claude 提案，代码执行**

开源 Python 项目，在 Hyperliquid 的 11 个永续合约市场公开运行交易基金。每个 4 小时周期由 Claude 提出目标权重、24 小时涨跌概率、止损与论点，再经确定性风险闸门约束后执行；模型从不下单。所有输入、决策、推理摘要、订单与成本记录并发布到 git 分支与静态仪表盘。仅做前向评估，不做回测，实盘上限 1,000 美元，默认需人工确认。安装使用 uv 与 Python 3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 提出交易提案，确定性风险闸门负责下单（模型从不直接发单）
- 所有决策、推理与成本记录并公开发布，含 Brier 评分与校准
- 多层安全：专用钱包、不可提现 agent key、1,000 美元实盘上限、20% 回撤熔断
- 支持 --fake-llm 离线模式与纸面账户，无需 API key 即可运行

## 适用场景

- 以纸面模式模拟观察 AI 交易决策流程
- 在 Hyperliquid 上以小额资金运行公开交易实验
- 查看公开仪表盘上每个周期的模型提案与执行记录

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: An open-source Python experiment that runs a trading fund in public across 11 perpetual futures markets. Claude prop
> L15: - Asks Claude for a target weight, the probability the price is higher in 24 hours, a stop and a short thesis for e
> L16: - Passes that proposal through a deterministic risk gate. The model never sends an order.

## 星数曲线

```mermaid
xychart-beta
    title "chase-manning/ai-hedge-fund 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-12-10", "2026-12-11"]
    y-axis "stars" 96 --> 99
    line [97, 98, 97, 97]
```

2026-11-12 97 → 2026-12-11 97（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `559d73259cc4` · [字段定义](../../DATASET.md)*
