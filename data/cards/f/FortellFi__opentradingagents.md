# FortellFi/opentradingagents

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/FortellFi/opentradingagents) · 个人维护

**让 AI agent 构建、回测并执行交易策略的本地指标库与仪表盘**

以 agent 插件形式安装的本地交易工作台：用户用自然语言描述策略想法，agent 从内置 Library（856 个指标、801 篇技术文章）组合规则，依次完成回测、模拟盘、实盘三个阶段。风控参数（单笔风险、日亏损、总亏损）由代码强制而非 AI 判断；交易所密钥存于本机 keychain，agent 不可见；实盘每笔挂交易所端止损。数据源含 Binance、Hyperliquid、Yahoo 等，回测数据仅限研究与回测用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 856 个指标与 801 篇技术文章组成的 Library（来自 LuxAlgo，署名并链接）
- 风控限额由代码强制执行，密钥存本机 keychain、agent 不可见
- describe→backtest→paper→live 四步流程，实盘运行锁定规则的副本
- live-check 命令将实盘交易与同日期回测逐笔对照

## 适用场景

- 用自然语言让 agent 把策略想法写成代码并回测
- 先在模拟账户验证策略，再授权小规模实盘
- 跨多个市场（ETF 列表/加密主流币）做组合回测评估想法
- 实盘运行后核对回测数字在真实成交中是否成立

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: Most dashboards show you charts and trades. OTA lets your AI agent do the whole job:
> L12: - **From idea to trade.** Describe an idea in plain words. Your agent writes it, tests it, runs
> L25: Install the plugin and your agent gives you this dashboard, running locally on your own

## 星数曲线

```mermaid
xychart-beta
    title "FortellFi/opentradingagents 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b608c6700755` · [字段定义](../../DATASET.md)*
