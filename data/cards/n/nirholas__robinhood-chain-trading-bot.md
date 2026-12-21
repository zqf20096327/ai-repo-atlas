# nirholas/robinhood-chain-trading-bot

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/nirholas/robinhood-chain-trading-bot) · [官网](https://nirholas.github.io/robinhood-chain-trading-bot/) · 个人维护

**面向 Robinhood Chain 交易者的自主交易 agent 框架（默认模拟盘）**

TypeScript 框架与可运行的 agent 舰队，针对 Robinhood Chain（chain ID 4663）：交易 NOXA 与 The Odyssey 上发行的 memecoin，对照 Chainlink 观察股票代币溢价。每个 agent 由策略+钱包+风险预算+日志组成，每笔订单经 Uniswap v3 模拟调用、fail-closed 风险引擎与 kill switch，决策写入 SQLite 日志并呈现于实时 dashboard。默认 paper 模式不触真实资金；live 模式需显式设置环境变量并提供私钥。四个策略中 llm-strategist 为可选、自带 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个策略：launch-sniper、momentum、premium-watch 与可选的 llm-strategist
- 执行前强制生效的风险层：仓位上限、日支出上限、滑点边界、冷却时间
- 三触发方式的 kill switch（信号、KILL 文件、API），只停新单不强平
- 实时 dashboard 与 SQLite 决策日志，记录每笔交易触发或拒绝的原因

## 适用场景

- 在 paper 模式下用真实行情数据模拟交易策略
- 监控股票代币相对 Chainlink 的溢价/折价并接收警报
- 为 memecoin 新发行配置带硬性风险上限的自动交易

## 场景标签

`Agent 框架` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **hood-traders** is a TypeScript framework and a runnable fleet of autonomous trading agents for Robinhood Chain (ch
> L32: - **Framework** (`src/framework/`): agent = strategy + wallet + risk budget + journal. Every tick
> L38:  Claude, OpenAI, Groq, or OpenRouter and it judges launches the other strategies discover, using

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/robinhood-chain-trading-bot 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-12 13 → 2026-12-21 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1a7705879dca` · [字段定义](../../DATASET.md)*
