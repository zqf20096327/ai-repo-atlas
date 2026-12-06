# taoshidev/vanta-network

⭐ 80 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/taoshidev/vanta-network) · [官网](https://taoshi.io) · 组织维护

**基于 Bittensor 的交易信号去中心化网络，供量化/深度学习交易者提交信号**

由 Taoshi 开发的 Bittensor 子网代码：矿工运行量化或深度学习交易系统，在市场时段内提交 LONG/SHORT/FLAT 交易信号，验证者核验、存储信号并追踪收益。网络覆盖外汇、加密货币、股票、商品等资产类别，内置抄袭检测、5% 日内/8% 日终回撤淘汰、闲置淘汰与手续费/滑点模拟等规则机制，以债务化打分系统按周分配奖励，并提供 Dashboard 与 vanta CLI（资产类别选择、抵押品与实体管理）。验证者与矿工安装需参照单独指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 矿工提交多资产类别交易信号（外汇/加密/股票/商品），部分 Hyperliquid 永续品种 24/7 交易
- 抄袭检测、回撤限额（5% 日内/8% 日终）与 60 天闲置三重淘汰机制
- 债务化打分系统按上周表现（PnL 与惩罚加权）设置权重并周中 UTC 周日零点结算
- 附带 vanta CLI 与交易指标可视化 Dashboard

## 适用场景

- 接入 Bittensor 子网运行量化或深度学习交易信号策略
- 运行验证者节点核验并记录矿工交易信号
- 通过 Dashboard 查看主网顶级交易者表现指标

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L34: Bittensor is a mining network, similar to Bitcoin, that includes built-in incentives designed to encourage computer
> L46: Miners run machine learning models. They send signals to the Validators.
> L56: Vanta receives signals from quant and deep learning machine learning trading systems to deliver the world's

## 星数曲线

```mermaid
xychart-beta
    title "taoshidev/vanta-network 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-14", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 75 --> 81
    line [77, 76, 77, 78, 80, 80]
```

2026-11-06 77 → 2026-12-06 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8c81d390274a` · [字段定义](../../DATASET.md)*
