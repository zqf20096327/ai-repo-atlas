# Riskstate/risk-engine

⭐ 14 · 推送 2026-11-17 · [GitHub](https://github.com/Riskstate/risk-engine) · [官网](https://riskstate.ai) · 组织维护

**给交易 agent 与资金台提供 BTC/ETH 交易前风控 API**

RiskState 提供交易前风控 API：一次调用基于 30+ 实时信号（价格衍生品、链上、宏观、DeFi 健康）返回仓位上限、杠杆上限与禁止动作，评估以 USD 计价，覆盖现货、永续合约与 DeFi 借贷三种场景。输出按 5 级策略分层（BLOCK 到 GREEN Expansion），每 60 秒更新，并给出字段消费顺序（binding precedence）。接入方式包括 REST API、SKILL.md 技能文件与 MCP Server。当前 beta 期免费（60 请求/分钟），非 USD 交易对的交叉汇率风险不在覆盖范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次调用返回 max_size_fraction、blocked_actions 等结构化风控约束
- 覆盖 BTC/USD 与 ETH/USD，支持现货、永续、DeFi 借贷三种市场
- 5 级策略分层与明确的字段消费顺序（binding precedence）
- 提供 SKILL.md 与 MCP Server 两种 agent 接入路径

## 适用场景

- AI 交易 agent 下单前查询仓位上限与禁止动作
- DeFi 借贷前传入钱包地址获取健康因子感知的风险上限
- 手动交易者在 Binance/Hyperliquid 下单前做快速风控检查

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6:  For trading agents, open-source systems, and capital desks. Spot and perpetual futures (perps). DeFi borrowing awar
> L129: Drop `SKILL.md` into your agent's repo. Compatible with Claude Code, Copilot, Cursor, and Gemini via skills.sh.
> L139: Four read-only tools: `get_risk_policy` (same parameters as the REST API), `get_market_structure`, `get_playbook_s

## 星数曲线

```mermaid
xychart-beta
    title "Riskstate/risk-engine 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `7de5e2b17743` · [字段定义](../../DATASET.md)*
